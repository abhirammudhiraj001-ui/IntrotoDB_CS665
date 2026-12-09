# Project Check-in 3 — CS-665

## High-Level Integration & Demonstration: Recipe Finder Mobile Application

**Abhiram Golkonda** · B855Q929

---

## 1. Application Integration and Front-End Integrity

### 1.1 Technology Stack

| Layer | Choice | Why |
|---|---|---|
| Platform | Android (min SDK 26, target SDK 34) | Same single-platform scope as Check-in 1 |
| UI | Kotlin + Jetpack Compose (Material 3) | Declarative screens that re-render automatically when data changes |
| ORM | **Room 2.6** (on SQLite) | Google's official ORM for Android; validates every SQL query at compile time |
| Async | Kotlin Coroutines + `Flow` | Queries run off the main thread; screens observe live query results |
| Tests | JUnit 4, AndroidX Test, Compose UI Test | Unit, database-integration and end-to-end UI tests |

### 1.2 Architecture

```
┌────────────────────────────── UI (Jetpack Compose) ──────────────────────────────┐
│  RecipeList · RecipeDetail · Add/Edit Recipe · Search · Pantry · What Can I Cook? │
└───────────────┬──────────────────────────────────────────────────────▲───────────┘
                │ user input                                           │ StateFlow
┌───────────────▼──────────────────────────────────────────────────────┴───────────┐
│  ViewModels  (hold form state, expose query results as StateFlow)                 │
└───────────────┬──────────────────────────────────────────────────────▲───────────┘
                │ RecipeForm (raw text)                                │ Flow<List<…>>
┌───────────────▼──────────────────────────────────────────────────────┴───────────┐
│  RecipeRepository  →  RecipeValidator (front-end integrity, pure Kotlin)          │
│       • rejects bad input BEFORE it reaches the DB                                │
│       • catches SQLiteConstraintException so the app never crashes                │
└───────────────┬──────────────────────────────────────────────────────▲───────────┘
                │ validated entities                                   │
┌───────────────▼──────────────────────────────────────────────────────┴───────────┐
│  ORM: Room  —  @Entity classes (6 tables) + RecipeDao (@Query / @Insert / @Update) │
└───────────────┬──────────────────────────────────────────────────────▲───────────┘
                ▼                       SQL                            │ rows
         SQLite database  recipe_finder.db  (PRAGMA foreign_keys = ON)
```

### 1.3 Mapping the Check-in 2 3NF Schema to the ORM

Each 3NF table became a Room `@Entity`. Table and column names were kept identical to the Check-in 2 DDL so that every hand-written query from earlier check-ins still works.

| 3NF Table | Room Entity | Keys / Constraints declared in the ORM |
|---|---|---|
| Categories | `Category` | PK `category_id`; UNIQUE index on `category_name` |
| Units | `MeasureUnit` | PK `unit_id`; UNIQUE `unit_name` (renamed class to avoid clashing with Kotlin's built-in `Unit`) |
| Recipes | `Recipe` | PK `recipe_id`; FK `category_id → Categories` (RESTRICT) |
| Ingredients | `Ingredient` | PK `ingredient_id`; UNIQUE `ingredient_name` with `COLLATE NOCASE` |
| Recipe_Ingredients | `RecipeIngredient` | Composite PK (`recipe_id`, `ingredient_id`); FK → Recipes **ON DELETE CASCADE**; FK → Ingredients, Units (RESTRICT) |
| Pantry | `PantryItem` | PK + FK `ingredient_id → Ingredients` (1-to-0..1) |

Example: the junction table from Check-in 2 written as a Room entity:

```kotlin
@Entity(
    tableName = "Recipe_Ingredients",
    primaryKeys = ["recipe_id", "ingredient_id"],
    foreignKeys = [
        ForeignKey(entity = Recipe::class, parentColumns = ["recipe_id"],
                   childColumns = ["recipe_id"], onDelete = ForeignKey.CASCADE),
        ForeignKey(entity = Ingredient::class, parentColumns = ["ingredient_id"],
                   childColumns = ["ingredient_id"], onDelete = ForeignKey.RESTRICT),
        ForeignKey(entity = MeasureUnit::class, parentColumns = ["unit_id"],
                   childColumns = ["unit_id"], onDelete = ForeignKey.RESTRICT)
    ],
    indices = [Index("ingredient_id"), Index("unit_id")]
)
data class RecipeIngredient(
    @ColumnInfo(name = "recipe_id") val recipeId: Long,
    @ColumnInfo(name = "ingredient_id") val ingredientId: Long,
    @ColumnInfo(name = "amount") val amount: Double,
    @ColumnInfo(name = "unit_id") val unitId: Long
)
```

On first launch, the database is seeded with the **exact same 4 recipes, 11 ingredient rows and 5 pantry items** used in Check-ins 1 and 2 (`SeedData.kt`), so results on screen can be checked against the earlier expected outputs.

### 1.4 How the ORM Powers the Core Features

| App Feature (Screen) | DAO Method | SQL behind it |
|---|---|---|
| Recipe list + category filter | `observeRecipes(categoryId)` | `Recipes ⋈ Categories ⟕ Recipe_Ingredients`, `GROUP BY` for ingredient count, `WHERE (:categoryId IS NULL OR r.category_id = :categoryId)` |
| Recipe detail | `observeRecipeHeader`, `observeRecipeLines` | 4-way join `Recipe_Ingredients ⋈ Ingredients ⋈ Units ⟕ Pantry` (shows ✓ if in pantry) |
| **Search by ingredient** (Check-in 2 Query 1) | `searchByIngredient(term)` | `… WHERE i.ingredient_name LIKE '%' \|\| :term \|\| '%'` |
| **What can I cook?** (Check-in 2 Query 2) | `observePantryMatches()` | `LEFT JOIN Pantry` + `SUM(CASE WHEN p.ingredient_id IS NULL …)` + `GROUP_CONCAT` of missing names |
| Add / edit recipe | `saveRecipe(recipe, lines)` (`@Transaction`) | `INSERT`/`UPDATE Recipes`, `DELETE` old links, look up or `INSERT` ingredient, `INSERT Recipe_Ingredients` — all-or-nothing |
| Delete recipe | `deleteRecipeById(id)` | `DELETE FROM Recipes` → links removed by `ON DELETE CASCADE` |
| Pantry add / remove | `addToPantry`, `deletePantry` | Find-or-create ingredient, then `INSERT INTO Pantry` |

The pantry matcher is the same query from Check-in 2, now running inside the app:

```kotlin
@Query("""
    SELECT r.recipe_id, r.recipe_name,
           COUNT(*) AS total_ingredients,
           SUM(CASE WHEN p.ingredient_id IS NULL THEN 1 ELSE 0 END) AS missing_ingredients,
           GROUP_CONCAT(CASE WHEN p.ingredient_id IS NULL THEN i.ingredient_name END, ', ') AS missing_names
    FROM Recipes r
    JOIN Recipe_Ingredients ri ON ri.recipe_id = r.recipe_id
    JOIN Ingredients i ON i.ingredient_id = ri.ingredient_id
    LEFT JOIN Pantry p ON p.ingredient_id = ri.ingredient_id
    GROUP BY r.recipe_id, r.recipe_name
    ORDER BY missing_ingredients ASC, r.recipe_name COLLATE NOCASE
""")
abstract fun observePantryMatches(): Flow<List<PantryMatch>>
```

Because it returns a `Flow`, adding Curry Powder on the Pantry tab immediately moves Chicken Curry to "Ready to cook" on the Cook tab, with no manual refresh.

### 1.5 Front-End Integrity and Validation

Validation is layered so that bad data is caught as early as possible, and the database is the final safety net.

| Layer | What it checks | Example |
|---|---|---|
| **1. Input widgets** | Max input length; numeric keyboard for amounts; dropdowns for Category and Unit (user can't type an invalid FK) | Unit is chosen from `Units`, so `unit_id` is always valid |
| **2. `RecipeValidator`** (before any DB call) | Required fields, lengths, allowed characters, amount > 0 and ≤ 10,000 with ≤ 2 decimals, at least one ingredient, no duplicate ingredient in one recipe, search term letters-only | `"-5"` → *Amount must be greater than 0*; `"Ch1cken"` → *Use letters, spaces, hyphens or apostrophes only* |
| **3. Normalization** | Trims and collapses spaces; Title-Cases ingredient names | `"  curry   POWDER "` → `Curry Powder`, so it matches the existing catalog row |
| **4. Repository checks** | Duplicate recipe names (case-insensitive); pantry item already present | *A recipe named "Tomato Pasta" already exists* |
| **5. Database constraints** | PK, FK, UNIQUE (`NOCASE`), `NOT NULL`; `@Transaction` rollback | Any `SQLiteConstraintException` is caught and shown as a message instead of a crash |

All errors are shown **inline under the field that caused them** (red outline + message), and all problems are reported at once rather than one at a time. Typing in a field clears its error. The search box only allows letters, so SQL `LIKE` wildcards (`%`, `_`) cannot be injected. All queries use Room's bound parameters (`:term`), never string concatenation, which prevents SQL injection.

---

## 2. Testing and Demo Video

### 2.1 Required Test Cases

These test cases cover the core features. The demo video follows them in order. **Auto** = also covered by an automated test.

| ID | Feature | Steps | Input | Expected Result | Auto |
|---|---|---|---|---|---|
| TC-01 | View recipes | Launch the app | — | 4 seeded recipes listed with category + ingredient count | `seedData_matchesCheckIn2` |
| TC-02 | Category filter | Tap **Dinner** chip, then **All** | — | Only Chicken Curry and Tomato Pasta; then all 4 | `categoryFilter_returnsOnlyDinner` |
| TC-03 | Recipe detail | Tap **Chicken Curry** | — | Chicken 500 g ✓, Onion 1 whole ✓, Curry Powder 2 tbsp (+ Pantry) | — |
| TC-04 | Validation – empty form | Recipes → **Add recipe** → **Save** with nothing filled | empty | Errors: *Recipe name is required*, *Choose a category*, *Instructions are required*, ingredient errors; nothing saved | `emptyForm_showsErrors_andStaysOnForm` |
| TC-05 | Validation – bad values | Name `Pasta<script>`, amount `-5`, amount `abc`, amount `1.255` | as listed | *contains invalid characters*, *must be greater than 0*, *must be a number*, *at most 2 decimal places* | `invalidAmount_showsAmountError`, `amountRules` |
| TC-06 | Validation – duplicates | Ingredients `Onion` and `onion`; then name `tomato pasta` | as listed | *"Onion" is listed twice*; *A recipe named "tomato pasta" already exists* | `duplicateIngredient_caseInsensitive_isRejected` |
| TC-07 | Add recipe | Name `Onion Soup`, Lunch, valid instructions, `onion` 4 whole | valid | Saved; appears in list; `onion` reuses existing **Onion** row (no duplicate in Ingredients) | `saveNewRecipe_reusesExistingIngredient_caseInsensitive` |
| TC-08 | Edit recipe | Open Chicken Curry → Edit → rename to `Chicken Curry (spicy)` → Save | valid | Name changes **and all 3 ingredients are still there** (roadblock fix) | `roadblockFix_updateKeepsIngredients` |
| TC-09 | Search | Search tab → type `chick` | `chick` | Chicken Curry, Chicken Salad | `query1_searchChicken_returnsCurryAndSalad` |
| TC-10 | Search validation | Type `%%` | `%%` | *Search using letters only*; no results | `searchWithSymbol_showsError`, `searchTerm_blocksLikeWildcards` |
| TC-11 | Pantry matcher | Cook tab | — | Veggie Omelette "Ready to cook"; others missing Curry Powder / Pasta / Lettuce | `query2_pantryMatcher_matchesCheckIn2Table` |
| TC-12 | Pantry add + live update | Pantry → add `curry powder` → Cook tab | `curry powder` | Saved as **Curry Powder**; Chicken Curry becomes "Ready to cook" | — |
| TC-13 | Pantry validation | Add `Curry Powder` again; add `123` | as listed | *Curry Powder is already in your pantry*; *Use letters…* | `pantry_addTwice_secondIsRejected` |
| TC-14 | Delete recipe (cascade) | Open Chicken Salad → Delete → confirm → Pantry → add `Lettuce` | — | Recipe gone; **Lettuce still exists** in the ingredient catalog (no deletion anomaly) | `deleteRecipe_cascadesLinks_butKeepsIngredientCatalog` |
| TC-15 | DB integrity | (automated) insert link to ingredient 999; insert `TOMATO` | — | FOREIGN KEY failure; UNIQUE failure | `foreignKey_rejectsUnknownIngredient`, `uniqueIndex_rejectsDuplicateIngredient_ignoringCase` |

**Automated test suites**

| Suite | Type | Count | How to run |
|---|---|---|---|
| `RecipeValidatorTest` | JVM unit tests (validation rules) | 15 | `./gradlew test` or right-click → Run |
| `RecipeDaoTest` | Instrumented, in-memory SQLite (ORM + SQL) | 11 | Emulator running → right-click → Run |
| `AddRecipeValidationUiTest` | Compose UI end-to-end | 3 | Emulator running → right-click → Run |

---

## 3. Overcoming Abstraction Roadblocks

### 3.1 The Roadblock: Editing a Recipe Silently Deleted Its Ingredients

My first version of "Edit recipe" saved changes with one Room call:

```kotlin
@Insert(onConflict = OnConflictStrategy.REPLACE)   // "insert, or overwrite if the id exists"
suspend fun upsertRecipe(recipe: Recipe): Long
```

It seemed perfect: one method for both add and edit. But after renaming "Chicken Curry" to "Chicken Curry (spicy)", the detail screen showed **no ingredients**, and Chicken Curry vanished from the "What can I cook?" list. There was no exception, no crash, and nothing in Logcat. The Kotlin code never touches `Recipe_Ingredients`, so the abstraction gave me no hint of where the rows went.

### 3.2 Bypassing the Abstraction to Find the Real SQL

**Step 1: Log the SQL Room actually runs.** I added a query callback to the database builder:

```kotlin
builder.setQueryCallback(
    { sql, args -> Log.d("RoomSQL", "$sql | args=$args") },
    Executors.newSingleThreadExecutor()
)
```

Logcat (`RoomSQL`) showed:

```
INSERT OR REPLACE INTO `Recipes` (`recipe_id`,`recipe_name`,`category_id`,`instructions`) VALUES (?,?,?,?)
  | args=[1, Chicken Curry (spicy), 1, Same steps, more chili.]
```

So Room was not running an `UPDATE`. It was running `INSERT OR REPLACE`. The log showed no `DELETE`, yet rows were disappearing.

**Step 2: Inspect the database directly.** In Android Studio's **Database Inspector**, I ran:

```sql
SELECT * FROM Recipe_Ingredients WHERE recipe_id = 1;   -- 0 rows (was 3)
PRAGMA foreign_key_list('Recipe_Ingredients');          -- on_delete = CASCADE for recipe_id
```

**Step 3: Read how SQLite implements REPLACE.** SQLite's documentation for the `REPLACE` conflict resolution explains that it **deletes the existing row and then inserts the new one**. With `PRAGMA foreign_keys = ON`, that hidden delete fires my own `ON DELETE CASCADE` rule from Check-in 2, which wipes every `Recipe_Ingredients` row for that recipe. Because SQLite performs the cascade internally, Room's query log never shows it.

**Step 4: Prove it with a test.** I wrote a test that reproduces the bug on purpose (`RecipeDaoTest.roadblock_insertOrReplace_silentlyWipesIngredients`):

```kotlin
assertEquals(3, dao.countLinks(1))
dao.insertOrReplaceRecipe(Recipe(1, "Chicken Curry (spicy)", 1, "Same steps, more chili."))
assertEquals(0, dao.countLinks(1))   // all 3 ingredient rows are gone
```

### 3.3 The Fix

- Edits now use `@Update`, which generates a real `UPDATE Recipes SET … WHERE recipe_id = ?` and never deletes the row:
  ```
  UPDATE OR ABORT `Recipes` SET `recipe_id` = ?,`recipe_name` = ?,`category_id` = ?,`instructions` = ? WHERE `recipe_id` = ?
  ```
- New recipes use `@Insert(onConflict = ABORT)`, so an id collision fails loudly instead of overwriting.
- The whole save (recipe row, old links removed, new links inserted) runs in one `@Transaction`, so a failure part-way can never leave a recipe with half its ingredients.
- The regression test `roadblockFix_updateKeepsIngredients` confirms the 3 ingredients survive an edit.

### 3.4 A Smaller Roadblock: "onion" vs "Onion"

In early testing, adding a recipe with `onion` created a **second** Ingredients row, so the pantry's "Onion" no longer matched the new recipe. The ORM was happy, because `'onion' != 'Onion'` under SQLite's default `BINARY` collation. I found this by running `SELECT * FROM Ingredients` in the Database Inspector. I fixed it in two places: the validator now normalizes names to Title Case, and the column is declared with `COLLATE NOCASE`, which makes the `UNIQUE` index and every `=` lookup case-insensitive. `uniqueIndex_rejectsDuplicateIngredient_ignoringCase` proves the database now rejects `TOMATO`.

### 3.5 Reflection

Room saved a lot of boilerplate, and its compile-time query checking caught several typos in column names. But this roadblock showed me that **"upsert" in the ORM did not mean "update" in the database**, and that my own correct design decision from Check-in 2 (cascade deletes) interacted badly with a framework default. The approach that worked was to stop trusting the Kotlin call, log the generated SQL, query the tables directly, and read the SQLite documentation for the exact statement. Then I wrote a failing test before fixing it. I now log Room's SQL during development by default.

---

## 4. AI Utilization (Follow-up to the Check-in 1 Plan)

As planned in Check-in 1, I used AI as a tutor and reviewer rather than as a code generator I didn't understand:

- **"Explain what SQL Room generates for `@Insert(onConflict = REPLACE)` versus `@Update`."** This helped confirm the root cause after I found `INSERT OR REPLACE` in the log.
- **"Why might a case-sensitive UNIQUE constraint let duplicate ingredient names in? Don't give me the fix yet."** This led me to look up SQLite collations myself.
- **"Review my validation rules for an ingredient-amount field. What edge cases am I missing?"** This pointed out that `"1e3"` and `"NaN"` parse as numbers in Kotlin, so I added a regex check before `toDouble()`.

I ran every query in the Database Inspector and every rule through the test suite to verify the answers myself.
