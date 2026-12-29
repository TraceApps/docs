# MCP tool catalog

## What this page is

Every tool that NutriTrace, LiftTrace, CookTrace, and NoteTrace expose over the **Model Context Protocol**, in one table per app. This is the reference for external AI clients (Claude Desktop, Cursor, Codex, VS Code, custom agents) that connect to each app's `/api/mcp`. The in-app Trace AI has its own separate tool set, cataloged in [Trace tool catalog](trace-tools.md).

Every app splits its MCP surface into the same three phases, each gated by its own scope + env var:

- **Read**: `mcp:read` + `MCP_ENABLED=1`. Always available when MCP is on.
- **Write**: `mcp:write` + `MCP_WRITE_ENABLED=1`. Log and change tools; everything they write shows up as normal entries in the app's own UI. Most only add entries; a few change what's there, such as CookTrace's `update_recipe` and `set_recipe_image`, which keep every change undoable from the recipe's History.
- **Destructive**: `mcp:destroy` + `MCP_DESTROY_ENABLED=1` + every call must include `confirm: true`.

Setup lives on each app's own MCP page: [NutriTrace](../nutritrace/mcp.md), [LiftTrace](../lifttrace/mcp.md), [CookTrace](../cooktrace/mcp.md), [NoteTrace](../notetrace/mcp.md). This page is the tool reference; the setup pages tell you how to turn it on.

## About the columns

- **Tool** is the exact `name` the MCP client sees; registered in `server/lib/mcp/tools/*.js`.
- **Purpose** is the one-line description an agent reads when deciding whether to call it.
- **Args** lists parameter names; `*` marks required. `date` defaults to today in the server's timezone.
- **Returns** describes the JSON shape wrapped in the MCP tool-response envelope.

## NutriTrace

Twenty-eight tools across three phases.

### Read tools (`mcp:read`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `get_goals` | Macro / micro / water targets | none | `goals` object plus `water_goal_ml` |
| `get_profile` | The user's gender and date of birth, as set on the Profile page or during onboarding | none | `gender`, `birthday` (`YYYY-MM-DD`); either is `null` when unset |
| `get_steps` | Daily step counts from connected wearables, one row per source | `start`, `end`, `source` | `start`, `end`, `steps[]` (`date`, `source`, `steps`, `synced_at`), `count`. Sources are never added together, and a day with no data is left out rather than shown as 0 |
| `get_body_composition` | Body-composition and scale observations, one observation per `date` + `source`; providers are never merged | `start`, `end`, `source` | `start`, `end`, `measurements[]` (`date`, `source`, `metrics`), `count`. Absent observations are omitted. |
| `get_daily_totals` | Summed nutrition + water for a day | `date` | `totals` (calories, macros, micros), `water_ml`, `item_count` |
| `list_diary_entries` | Raw item list from a diary day | `date` | `date`, `items[]`, `count` |
| `get_daily_totals_range` | `get_daily_totals` for every logged day in a date range | `start`, `end` | `start`, `end`, `totals[]` (one `get_daily_totals` result per logged day), `count` |
| `list_diary_entries_range` | Raw item lists for every logged day in a date range, at most 366 logged days per call | `start`, `end` | `start`, `end`, `entries[]` (`date`, `items[]`, `count`), `count` |
| `search_foods` | Text search over the user's local catalog | `query*`, `limit` | Match array (id, name, brand, barcode, portion, unit, nutrition) |
| `search_external_foods` | Search Open Food Facts and USDA FoodData Central by name or barcode, like the app's food search, under the user's settings (USDA only with USDA on and an API key) | `query` or `barcode` (one is required), `source` (`all`, `off`, `usda`; default `all`), `limit` (per source, default 10, max 25) | `sources[]` (`source`, `status`: `ok`, `no_match`, `not_set_up`, `disabled`, `unreachable` or `offline`, `count`, `message`) and `items[]` (`ref` such as `off:<barcode>` or `usda:<fdcId>`, `source`, name, brand, barcode, `fdc_id`, `data_type`, portion, unit, `nutrition_basis`, `serving`, `alt_units`, `nutriscore`, `completeness`, `nutrients_reported`, nutrition for the portion). An error only when no source could answer. Saves nothing. |
| `get_recent_foods` | Most-logged foods in the last 14 days, or within `start`/`end` when given | `limit`, `start`, `end` | Same shape as `search_foods` plus `last_logged_on` |
| `search_meals` | Search saved meals by name, or browse all when `query` is omitted | `query`, `limit`, `include_recipes` | Match array (id, name, is_recipe, servings, portion, unit, nutrition, favorite, usage_count, last_used_at). Recipes excluded by default. |
| `get_recent_meals` | Most-recently-used saved meals, ordered by `last_used_at`; `start`/`end` filter by the date last used | `limit`, `include_recipes`, `start`, `end` | Same shape as `search_meals` |
| `get_meal_details` | Full contents of one saved meal or recipe (items[] + meta) | `meal_id*` | Meal meta plus `item_count` and `items[]` (name, portion, unit, quantity, per-item nutrition, source food id when known) |

**Date ranges.** `start` and `end` are `YYYY-MM-DD` and inclusive. Leave either out to leave that side open, for example only `start` for everything from that date on, including future-dated entries. With neither, the two range tools, `get_steps`, and `get_body_composition` cover the last 90 days ending today (server time). A reversed range or an impossible date such as `2026-02-31` returns an error. For more than 366 logged days, split `list_diary_entries_range` into several calls or use `get_daily_totals_range`, which has no limit.

### Write tools (`mcp:write`)

Additive; nothing is edited or deleted (`log_external_food` may add one food to the catalog). Every write refuses if the target day is tombstoned (erased via the app), so an agent has to say so instead of silently resurrecting the day.

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `log_food` | Append a food from the user's catalog | `food_id*`, `date`, `meal`, `quantity`, `portion`, `unit`, `notes` | `logged` echo + `total_items_on_day`. Bumps `foods.usage_count` + `last_used_at`. |
| `log_external_food` | Log a product from `search_external_foods` | `ref*`, `date`, `meal`, `quantity`, `portion`, `unit`, `notes` | As `log_food`, plus `food` (`id`, name, brand, portion, unit, `ref`, `created`, `reused_by`: `source` or `barcode`). Uses the user's food for the product when there is one (saved by an earlier call, or in the app under the same barcode or `fdcId_<id>`), otherwise reads the product from its source and saves it to the catalog once, as the app's import does. Never creates a duplicate. Refuses a product with no calories from its source, and a unit other than the product's own. |
| `log_water` | Add a water log entry (milliliters) | `amount_ml*`, `date`, `time` | `logged` echo + `total_ml_on_day` |
| `log_meal` | Log every item of a saved meal | `meal_id*`, `date`, `meal` | Item count + `total_items_on_day`. Recipes explicitly excluded (`is_recipe=1`). |
| `log_body_stat` | Set weight / body-fat / lengths on a day | `stats*` (object), `date` | Cleaned stats plus `current_stats`. Rejects untagged legacy body_stats (user must save once via the app to attach unit tags). |
| `log_diary_batch` | Log up to 100 foods, meals and recipes across any days in one call | `entries*` (1 to 100; each has `food_id` or `meal_id`, plus `date`, `meal`, `quantity`, `portion`, `unit`, `servings`, `notes`) | `logged` list, `items_added`, `days`. Every entry is checked first; if any is invalid, nothing is written. |

### Destructive tools (`mcp:destroy` + `confirm: true`)

Belt-and-suspenders safety: the client already prompts per action (Claude Desktop, Cursor), and the tools *additionally* refuse without an explicit `confirm: true` in the arguments. A hallucinated call from a client that skips prompts still gets rejected.

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `delete_diary_entry` | Remove one item from a diary day | `entry_index*` (0-based, from `list_diary_entries`), `date`, `confirm*` | The removed entry (so the agent can offer to re-log it as undo) |
| `edit_diary_entry` | Patch one item's `quantity`, `portion`, `meal`, or `notes` | `entry_index*`, `date`, `patch*`, `confirm*` | `before` and `after` shapes. Portion change rescales nutrition. Refuses on recipe-splits and legacy flat-nutrition items. |
| `create_food` | Add a new food to the catalog | `name*`, `portion*`, `unit*`, `nutrition*`, `brand`, `category`, `barcode`, `notes`, `confirm*` | New food id + normalized fields. Rejects duplicates (case-insensitive name+brand). Caps per-nutriment values at 100000 to keep hallucinated numbers out of the catalog. |
| `create_meal` | Save a meal or recipe from foods in the catalog | `name*`, `items*`, `is_recipe`, `servings`, `total_amount`, `notes`, `confirm*` | The new meal with its id, items and nutrition |
| `update_meal` | Change a saved meal or recipe | `meal_id*`, `name`, `notes`, `servings`, `total_amount`, `items` (replace all), `add_items`, `remove_item_indexes`, `confirm*` | The meal after the change |
| `delete_meal` | Remove a saved meal or recipe | `meal_id*`, `confirm*` | The removed meal (so the agent can offer to save it again). Diary entries keep their own copy. |
| `update_food` | Change a food in the catalog | `food_id*`, `name`, `brand`, `portion`, `unit`, `nutrition`, `categories`, `barcode`, `notes`, `confirm*` | The food after the change. A new portion needs nutrition for that portion. |
| `delete_food` | Remove a food from the catalog | `food_id*`, `confirm*` | The removed food (so the agent can offer to add it again). Diary entries keep their own copy. |

### NutriTrace scoping guarantees

Every tool query prepends `WHERE user_id = ?`. `search_external_foods` and `log_external_food` reach outside the server, but only Open Food Facts and USDA FoodData Central, through the same path as the app's own searches (local Open Food Facts copy first when set up, nothing at all with `OFF_LOCAL_ONLY=1`). A token cannot read, write, or destroy anything outside its owner's account, even for admins. A static wiring test (`scripts/mcp-wiring.test.js`) fails CI if a future tool omits the scoping clause.

Tokens can hold any combination of scopes independently. Common configurations:

- **Read-only** (`mcp:read`): a "look at my data" token for read-mostly agents.
- **Read + write** (`mcp:read` + `mcp:write`): typical "help me log stuff" agent.
- **Full** (`mcp:read` + `mcp:write` + `mcp:destroy`): power-user token; every destructive call still needs `confirm: true`.

### NutriTrace rate limits

Same per-token bucket as the Federation API: 60 requests per minute by default (`API_RATE_LIMIT_PER_MIN`). Responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` (unix seconds). 429s carry `Retry-After`.

### Not currently exposed (NutriTrace)

Deliberately not in the current MCP surface:

- `delete_diary_day` (whole-day nuke). Blocked by tombstone-resurrection semantics; single-entry delete covers the common "I logged the wrong day" case safely.
- `log_recipe`. Recipes vary in yield semantics; logging component foods with `log_food` is the safe path today.
- `list_meals`, `get_food_by_id`. Trivial to add; deferred until real demand.
- MCP prompts capability (guided workflows). Planned; no ETA.

## LiftTrace

Nineteen tools across three phases.

### Read tools (`mcp:read`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `get_workout` | Full detail of one day's workout | `date` | `date`, `logged`, `name`, `completed`, `duration_min`, `exercises[]` (each with `sets[]`: reps, weight, completed, warmup, rpe) |
| `get_workouts` | Every session in a date range, in full detail | `start`, `end`, `limit` (default 30, max 100) | `workouts[]` (as `get_workout`, plus `session_seq` for days with more than one session), `count`, `total`, `truncated`. Both bounds omitted means the last 90 days; one bound leaves the other side open. The most recent sessions in the range come back first when more matched. |
| `list_recent_workouts` | Summaries of the most recent logged workouts | `limit`, `start`, `end` | `workouts[]` (date, name, completed, exercise_count, total_volume), `count`. Optional inclusive bounds narrow the history it draws from. |
| `get_records` | Personal records per exercise: max weight, rep count, date, estimated 1RM; the longest hold for a timed exercise | `exercise_name`, `start`, `end` | `records[]`, `count`. With `start`/`end`, these are the best lifts within those dates, not all-time records. |
| `get_exercise_progress` | Per-session progress for one exercise over a range (the last 90 days when no dates are given) | `exercise_name*`, `start`, `end` | `progress[]` (date, maxWeight, totalVolume, sets, avgRpe). Ambiguous name matches return a `candidates[]` disambiguation list instead of guessing. |
| `search_exercises` | Search the exercise catalog by name | `query*`, `limit` | `exercises[]` (exercise_id, name, category, equipment, load_type), `count` |
| `list_programs` | The caller's programs, owned or coach-assigned | none | `programs[]` (program_id, name, duration_weeks, is_active, template_count), `count` |
| `get_active_program` | The active program's current week + every weekly template | none | `active`, `program_id`, `name`, `duration_weeks`, `advance_mode`, `current_week`, `paused_days`, `templates[]` (each with its `template_id`, name, day label and exercises) |
| `get_body_stat` | Weight / body-fat / measurements for a day | `date` | `date`, `logged`, `stats` |
| `get_body_stats` | The same for every logged date in a range | `start`, `end` | `stats[]` (date, logged, stats), `count`. Both bounds omitted means the last 90 days; dates with nothing logged are absent. |
| `list_progress_photos` | Progress photos with their dates, newest first | `start`, `end` (default: the last year) | `photos[]`, `count` |
| `get_cardio` | Cardio sessions (runs, rides, rows, walks, swims) in a date range, oldest first | `start`, `end`, `activity` (case-insensitive substring: `run` matches Running and Trail run) | `start`, `end`, `cardio_enabled`, `sessions[]` (id, date, activity, duration_min, distance, distance_unit, avg_hr, notes, external_id, is_template, created_at), `count`. Both bounds omitted means the last 90 days; one bound leaves the other side open. Reads work with **Track Cardio** off; `cardio_enabled` says whether it's on. |
| `get_excused_days` | Days marked as excused (couldn't train) in a date range, oldest first | `start`, `end` | `start`, `end`, `excused_days[]` (date, reason, note), `count`. Both bounds omitted means the last 90 days; one bound leaves the other side open. |

### Write tools (`mcp:write`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `start_program_workout` | Start a program's workout day on a date, as Load Workout in the app does | `template_id` (default: the active program's next day), `date` | `ok`, `started`, `new_session`, `workout_id`, `date`, `name`, `template_id`, `template_name`, `day_label`, `program_id`, `program_name`, `program_week`, `duration_weeks`, `completed`, `exercises[]` (each with its planned `sets[]`). The next day is the one after the last finished before that date, wrapping to the first. Planned with this week's targets, last session's weights (Auto-Fill Last Weights) and Auto Warm-Ups from the account's settings; never marked finished. Goes into an empty workout on that date, else a new workout of the day. Sent again, returns the workout already started with `started: false`. Sends no webhook. Also `POST /api/v1/workouts/:date/start`. |
| `log_set` | Log one completed set to an exercise on a day | `exercise_id*`, `reps` (or `duration_sec` for a timed exercise; from the next release `duration_l_sec` and `duration_r_sec` for a hold timed per side, `duration_sec` then the shorter side), `weight`, `rpe`, `warmup`, `completed`, `date`, `workout_id` | `ok`, `exercise_id`, `exercise_name`, `workout_id`, `logged_set`, `filled_planned_set`, `sets_on_exercise`. In an unfinished workout with a planned set of that exercise still to do (of the same kind, warm-up or working), fills the next one, keeping planned values not sent; otherwise adds the set, creating the exercise entry for that day if it isn't there yet. On a day with several workouts it goes to `workout_id`, else the first unfinished one with that set planned, else the newest unfinished program day, else the day's first. Requires a real `exercise_id` from `search_exercises` (does not create new catalog exercises). Goes through the same Option C merge (`mergeExercises`) the app's own save uses, so a concurrent app save arriving mid-call can't be overwritten. A set that beats the exercise's record sends the `pr.set` webhook, as a save in the app does. |
| `log_body_stat` | Set weight / body-fat / measurements on a day | `weight`, `weight_unit` (`kg`\|`lb`), `bodyFat`, `waist`, `hips`, `neck`, `chest`, `biceps`, `thighs`, `calves`, `date` | `ok`, `date`, `logged`, `stats`. Merges into existing values via `mergeStatsObject`, which allowlists the known body-stat keys, so a malformed payload can't put stray fields in the stored JSON. Sends the `body_stat.logged` webhook on every save, as the app does. |
| `add_progress_photo` | Attach an image you already host to a date as a progress photo | `url*`, `date` (default today) | `ok`, `photo`. Takes a URL, not file bytes. |
| `log_cardio` | Log one cardio session | `activity*`, `duration_min*` (minutes), `distance`, `distance_unit` (`km`\|`mi`, default km), `avg_hr`, `notes`, `date` (default today), `external_id` (up to 200 characters) | `ok`, `created`, `session`. Refused while **Track Cardio** is off for the account: an error result whose `structuredContent` is `{error, code: "cardio_disabled"}`. A repeated `external_id` returns the session already logged with `created: false` instead of a second copy. Sends the `cardio.logged` webhook for a new session. |

### Destructive tools (`mcp:destroy` + `confirm: true`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `delete_workout` | Permanently delete a day's entire workout | `date*`, `confirm*` | `ok`, `deleted`, `date`. Hard delete, matching `DELETE /api/workout/:date`'s existing semantics: no soft-delete step. |

### LiftTrace scoping guarantees

Every tool query scopes on an ownership column: `user_id` for `workout_log` / `body_stats_log` / `cardio_log`, `assigned_to` for `program_assignments`, `created_by` for `exercises` / `programs` (with `is_global = 1` rows intentionally shared across every user; that's the point of a global exercise, not a leak). A token cannot read, write, or destroy anything outside its owner's account, even for admins. A static wiring test (`scripts/mcp-wiring.test.js`) fails CI if a future tool omits the scoping clause. MCP tokens always belong to a real user account; see [the MCP setup page](../lifttrace/mcp.md) for why API Tokens only appears on a multi-user instance.

### LiftTrace rate limits

Same per-token bucket model as NutriTrace's: 60 requests per minute by default (`API_RATE_LIMIT_PER_MIN`). Responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` (unix seconds). 429s carry `Retry-After`.

### Not currently exposed (LiftTrace)

Deliberately not in the current MCP surface:

- `edit_workout` / `edit_set`. `log_set` covers the primary "log what I just did" case; patching an existing set adds ambiguity (which set, by what identity) without a clear demand signal yet.
- `log_workout` (a whole ad-hoc session in one call). `log_set` per-set is simpler and safer to reason about for a first pass; revisit if agents end up chaining many `log_set` calls per session.
- Superset detail, coach prescriptions. Trivial to add; deferred until real demand.
- MCP prompts capability (guided workflows). Planned; no ETA.

## CookTrace

Twenty-seven tools across three phases.

### Read tools (`mcp:read`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `search_recipes` | Text search over the user's own recipes, or every recipe when `query` is left out, page by page | `query`, `limit`, `offset` | `items[]` (id, name, description, servings, prep/cook/total minutes, rating, tags), with `total` (every match), `offset`, `next_offset` (null on the last page), `complete`, and `more` saying where the rest starts; `count` is the rows on this page |
| `get_recipe` | Full detail of one recipe | `recipe_id*` | Ingredients (grouped), steps, servings, timings, tags, tools, nutrition, `img_url`, rating, favorite, category, `cookbooks` (id and name of each cookbook it's in that the caller can see), cook_count, last_cooked_at |
| `recent_recipes` | Most recently added or updated recipes | `limit` | Summary array, newest first |
| `list_pantry` | Search / list the pantry, page by page | `query`, `in_stock_only`, `limit`, `offset` | `items[]` (id, name, brand, in_stock, quantity, unit, category, expires_on), with `total` (every match), `offset`, `next_offset` (null on the last page), `complete`, and `more` saying where the rest starts; `count` is the rows on this page |
| `list_shopping_list` | Current shopping list | `include_checked` | Item array (id, name, quantity, unit, aisle, checked), sorted by aisle |
| `list_recipe_categories` | The caller's recipe categories, in the app's order | (none) | `categories[]` (id, name, recipe_count) |
| `list_cookbooks` | The caller's cookbooks and the ones shared with them | (none) | `cookbooks[]` (id, name, description, `smart`, `smart_filter` for a smart one, recipe_count, `shared_by` for one shared with the caller, `can_edit`) |
| `list_cook_diary` | Cook diary entries (logged + planned), page by page | `date_from`, `date_to`, `kind`, `limit`, `offset` | `items[]` (id, recipe_id, recipe_name, date, kind, servings, notes, meal_type, rating, any_day), with `total` (every match), `offset`, `next_offset` (null on the last page), `complete`, and `more` saying where the rest starts; `count` is the rows on this page |

### Write tools (`mcp:write`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `log_cook` | Log that the user cooked a recipe | `recipe_id*`, `date`, `servings`, `notes`, `meal_type`, `rating` | `logged` echo plus updated `recipe_cook_count` / `recipe_last_cooked_at`. Can log against a recipe someone else shared with the caller's Kitchen, matching the app's own "I cooked this" button. |
| `add_shopping_item` | Add one item to the shopping list | `name*`, `quantity`, `unit`, `aisle` | The created item |
| `check_shopping_item` | Mark a shopping list item checked/unchecked | `item_id*`, `checked*` | `ok`, `item_id`, `name`, `checked` |
| `update_pantry_stock` | Update an existing pantry item's stock/quantity | `item_id*`, `in_stock`, `quantity` | `ok`, `item_id`, `name`, `in_stock`, `quantity`. Does not create new pantry rows. |
| `update_pantry_item` | Rename or tidy an existing pantry item (from the next release) | `item_id*`, `name`, `brand`, `notes`, `category_id` (one of your pantry categories; `null` takes it off) | `ok`, `item_id`, `was`, `name`, and `changed` (the fields that differed). Only the fields sent change; only your own items. |
| `update_recipe` | Change one of the caller's recipes; only the fields sent change | `recipe_id*`, `name`, `description`, `servings`, `prep_minutes`, `cook_minutes`, `rest_minutes`, `total_minutes` (`null` goes back to the sum), `ingredients` (replaces the list; pantry links kept by name), `steps` (replaces the list), `tags`, `source_url`, `notes`, `nutrition` (per serving, by key: `calories`, `proteins`, `carbohydrates`, `fat`, `fiber`, `sugars`, `sodium` and the rest the app's Nutrition Facts box shows; `null` removes one; merged), `category` (an id or name from `list_recipe_categories`, any case; `null` takes it off; an unknown or ambiguous name is an error, never a new category), `favorite`, `rating` (1 to 5, `null` for none) | `changed` (the fields that differed; `[]` and nothing saved when none did) and `updated`: id, name, servings, counts, `img_url`, `nutrition`. Saves as the app does: the replaced copy is kept as an earlier version and a change to what you cook is a new version in History, so every edit can be undone in the app. Favorite and rating aren't part of a version, so changing them adds none. |
| `set_recipe_image` | Set a recipe's photo | `recipe_id*`, `image_url` (public http/https, fetched through the address guard; your server's own network only with `ALLOW_PRIVATE_RECIPE_URLS`) or `image_data` (base64, with or without a `data:` prefix) | `updated`, with the new `/uploads/...` path. JPEG, PNG, WebP, GIF, AVIF or HEIC by its bytes, up to 12 MB. The previous photo stays in the earlier version. |
| `plan_cook` | Plan a recipe for a day, as the app's Plan a Cook does | `recipe_id*`, `date*`, `any_day` (some day of the week the date falls in), `meal_type`, `servings` (leave out unless the user said; the list then uses the recipe's own), `notes` | `planned`: entry_id, recipe_id, recipe_name, date, any_day, meal_type, servings, notes. Never logs a cook. Can plan a recipe shared with the caller, as the app can. |
| `update_plan` | Change a planned cook; only the fields sent change | `entry_id*`, `date` (without `any_day`, puts it on that day), `any_day`, `meal_type`, `servings`, `notes` (`null` clears the last three) | `changed` (`[]` when nothing differed) and `planned`. When the shopping list already holds the cook's ingredients, it follows the change as it does in the app, and `shopping_list` says how many lines were added, changed or removed. Logged cooks are refused. |
| `add_recipe_to_cookbook` | Put recipes in a cookbook, after the ones already there | `cookbook_id*`, `recipe_ids*` (1 to 100) | `added`, `already_in`, and `not_found` (ids the caller can't open, skipped). The caller's own cookbook, or one shared through a kitchen where they're Sous Chef. A smart cookbook is refused: its filter decides what's in it. |
| `remove_recipe_from_cookbook` | Take recipes out of a cookbook | `cookbook_id*`, `recipe_ids*` (1 to 100) | `removed` and `not_in`. The recipes stay in the library and in other cookbooks. Same rules as `add_recipe_to_cookbook`. |
| `update_cookbook` | Rename a cookbook or change its description (from the next release) | `cookbook_id*`, `name`, `description` (`null` clears it) | `cookbook` (id, name, description) and `was` (the name and description before). Only the fields sent change. The caller's own cookbook, or one shared through a kitchen where they're Sous Chef. A smart cookbook can be renamed; its filter stays as it is. |
| `add_recipe_to_shopping_list` | Add a recipe's ingredients to the shopping list, as the Shopping screen's add recipe | `recipe_id*`, `servings`, `only_missing` (default true) | `ok`, `recipe_id`, `added` (lines new or added to), `updated`, `removed` and `changed`. Amounts of an ingredient already on the list add up; in-stock pantry items are skipped unless `only_missing` is false. Your own recipes or ones shared with you, the same rule as the app's add recipe. |
| `add_plan_to_shopping_list` | Build the shopping list from the plan, as the Shopping screen's build from plan | `from`, `to` (`YYYY-MM-DD`, default today to 7 days ahead), `only_missing` (default true) | `ok`, `added`, `updated`, `removed`, `changed`, `planned_cooks`, `from` and `to`. Each planned cook at its planned servings; building the same range again replaces its share, and cooks no longer planned leave the list. Recipes no longer shared with you are left out. |

### Destructive tools (`mcp:destroy` + `confirm: true`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `create_recipe` | Add a new recipe | `name*`, `ingredients*` (flat `{name, qty, unit, note}` list), `steps*` (plain strings), `description`, `servings`, `prep_minutes`, `cook_minutes`, `rest_minutes`, `total_minutes`, `tags`, `source_url`, `notes`, `nutrition` (per serving, by key: `calories`, `proteins`, `carbohydrates`, `fat`, `fiber`, `sugars`, `sodium` and the rest the app's Nutrition Facts box shows; `null` removes one), `confirm*` | The created recipe's id + counts. Fans out to the caller's Kitchen the same way `POST /api/recipes` does. |
| `import_recipe_from_url` | Import a recipe from a web page, as the app's URL import does | `url*`, `tier` (`standard`, `enhanced` or `smart`; without it, the user's choice in Settings), `confirm*` | `created` and the `tier` that read it, or `skipped` with `existing_id` when the recipe (same name or link) is already in the library. `standard` named here uses the page's data only, never AI; `smart` needs an AI provider set up for Trace. |
| `add_pantry_item` | Add a new pantry catalog item | `name*`, `quantity`, `unit`, `category`, `in_stock`, `expires_on`, `notes`, `confirm*` | The created item. Rejects a duplicate top-level name (case-insensitive). `category` is free text, not resolved against the app's category catalog. |
| `delete_cook_diary_entry` | Remove one cook diary entry | `entry_id*`, `confirm*` | The removed entry. Recomputes the linked recipe's cook_count / last_cooked_at. |
| `remove_shopping_item` | Remove one shopping list item | `item_id*`, `confirm*` | The removed item |
| `delete_recipe` | Delete one of the caller's own recipes, as the app's Delete does | `recipe_id*`, `confirm*` | `deleted` and `logged_cooks_kept` (logged cooks stay in the diary). Refused while the recipe is planned for today or later; the error lists those plans so they can be removed or changed first. |
| `create_cookbook` | Make a new, empty cookbook, after the caller's others (from the next release) | `name*`, `description`, `confirm*` | `created` (id, name, description). A regular cookbook, to fill with `add_recipe_to_cookbook`; smart cookbooks are made in the app. |
| `delete_cookbook` | Delete one of the caller's own cookbooks, as the app's Delete does (from the next release) | `cookbook_id*`, `confirm*` | `deleted` (id, name). The recipes in it stay in the library and in other cookbooks. A cookbook shared with the caller is refused: only its owner can delete it. |

### CookTrace scoping guarantees

Every tool query prepends `WHERE user_id = ?`, with one deliberate exception: `log_cook`'s recipe lookup is unscoped in SQL, mirroring `POST /api/recipes/:id/cooked` exactly, so it can find a recipe someone else shared with the caller's Kitchen. `plan_cook` likewise reads a recipe shared with the caller, after the same share check the app's planner makes. Ownership is then checked in code (`recipe.user_id === caller OR recipe.visibility === 'group'`) before anything is written, and the write itself is scoped to the caller. `list_cookbooks`, `get_recipe`'s `cookbooks` and the cookbook tools also see cookbooks shared with the caller, through the share's grantee, and use the app's own cookbook code: a cookbook changes only for its owner or a Sous Chef of a kitchen it's shared with, only its owner can delete it, and only recipes the caller can open (their own, or shared with them) are added. A static wiring test (`scripts/mcp-wiring.test.js`) fails CI if a future tool omits its scoping clause.

### CookTrace rate limits

Same per-token bucket model as NutriTrace's and LiftTrace's: 60 requests per minute by default (`API_RATE_LIMIT_PER_MIN`). Responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` (unix seconds). 429s carry `Retry-After`.

### Not currently exposed (CookTrace)

Deliberately not in the current MCP surface:

- `edit_cook_diary_entry`. `log_cook` and `delete_cook_diary_entry` cover the log and `update_plan` changes a plan; the app edits a logged cook.
- Smart cookbooks' filters, sharing cookbooks, creating, renaming or deleting categories, and anything to do with Kitchens. Done in the app.
- `delete_pantry_item`. Deliberately excluded: pantry items are linked from recipes. `delete_recipe` and `delete_cookbook` are the library deletes, for agents that manage the recipe collection.
- MCP prompts capability (guided workflows). Planned; no ETA.

## NoteTrace

Fifteen tools across three phases. They're the same tools NoteTrace's in-app Trace uses, defined once in `server/lib/note-tools.js`.

### Read tools (`mcp:read`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `search_notes` | Full-text search over titles, text, checklist items, voice note transcripts, and image text; or every note in a view or label when `query` is empty, page by page | `query`, `label`, `view` (`notes`\|`archive`\|`trash`\|`reminders`), `limit` (per page, up to 50, default 10), `offset` | `count` (every match), `offset`, `returned`, `next_offset` (null on the last page), `complete`, and `notes[]` (id, title, kind, a text preview or up to 8 open items with the checked count, labels, pinned, archived, read_only, reminder, updated_at; with a query, `matches`: up to 3 passages where the words appear) |
| `get_note` | One note in full | `id*` | Title, Markdown text or every item with its checked state and due date, labels, color, pinned, archived, read_only, trashed, reminder, sharing, dates, image text, voice note transcripts |
| `read_notes` | Several notes in full in one call, to go through many | `ids*` (up to 25) | `notes[]` as `get_note`, about 16,000 characters per call (a long note's text is cut at 8,000 and ends in "…(truncated)"); `not_read` lists ids for another call, `not_found` ids it can't find, `failed` notes that couldn't be read just now (offline, say) with why, and a note too big to share a call says `too_long` (read it with `get_note`) |
| `list_labels` | Labels with note counts | none | `labels[]` (name, number of notes) |
| `list_reminders` | Notes with reminders, soonest first | `upcoming_only` | `reminders[]`: note summaries (as `search_notes`), each with the next time it fires and its repeat |
| `list_tasks` | The user's tasks: open items with a due date, plus every open item on checklists set to Show in Tasks; dated first (soonest first), then undated | `due_by` (YYYY-MM-DD), `include_undated` (default true, or false when `due_by` is set), `limit` (up to 100, default 40), `all_checklists` (every open item, shopping lists included) | `count` and `tasks[]` (text, due, note_id, list) |

### Write tools (`mcp:write`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `create_note` | Create a text note or a checklist | `title`, `text`, `kind` (`text`\|`checklist`), `items`, `labels`, `color`, `pinned`, `show_in_tasks` (checklists) | `ok` and the new note, as `get_note`. Labels are matched by name and created when missing. |
| `update_note` | Change the title, replace the text, or change color, pinned, archived, or Show in Tasks; make a note Read Only | `id*`, `title`, `text`, `color`, `pinned`, `archived`, `show_in_tasks` (checklists), `read_only` (true only: only the user can turn it off) | `ok` and the updated note. The previous text is kept in version history. |
| `append_to_note` | Add to the end: a paragraph on a text note, one item per line on a checklist | `id*`, `text*` | `ok` and the updated note |
| `add_checklist_items` | Add items to a checklist | `id*`, `items*`, `due` (YYYY-MM-DD, for every new item) | `ok`, how many were added, and the updated note |
| `check_checklist_item` | Check or uncheck an item found by its text (exact match first, then the only item containing the text) | `id*`, `item*`, `checked` (default true) | `ok`, the item's text, and its new state; an error when no item or more than one matches |
| `set_due_date` | Set or clear a checklist item's due date, found by its text (as `check_checklist_item`) | `id*`, `item*`, `due` (YYYY-MM-DD), `clear` | `ok`, the item's text, and its due date (null when cleared) |
| `set_reminder` | Set or clear a reminder | `id*`, `at` (`2026-09-20T09:00` in `time_zone`, or ISO with an offset), `repeat` (`daily`\|`weekly`\|`monthly`\|`yearly`), `clear`, `time_zone` (IANA, like `America/New_York`) | `ok` and the reminder (next time, repeat), or `cleared`. Owner only. |
| `set_labels` | Replace a note's labels by name | `id*`, `labels*` (empty removes all) | The labels now on the note |

### Destructive tools (`mcp:destroy` + `confirm: true`)

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `move_to_trash` | Move a note to the trash (restorable for 30 days) | `id*`, `confirm*` | `ok` and the trashed note's title. Owner only. |

### NoteTrace scoping guarantees

Every tool acts as the token's owner through the same notes layer the app uses: the owner's notes plus notes shared with them. A note shared as view-only can be read but not changed, and reminders and trash are owner-only, matching the app. Labels are personal, as in the app. `set_reminder` reads a time without an offset in `time_zone`, else the zone of the user's latest reminder set from a device, else the server's.

### NoteTrace rate limits

60 requests per minute per token by default (`API_RATE_LIMIT_PER_MIN`), with the same `X-RateLimit-*` headers and `Retry-After` on 429.

### Not currently exposed (NoteTrace)

- Deleting a note forever, emptying the trash, and deleting labels. Trash is the only destructive tool, and it's restorable for 30 days.
- Sharing (adding or removing people). Deliberately left to the app.
- Images and voice notes. Their text is readable through `get_note`, but files can't be added.

## Related

- [Model Context Protocol setup (NoteTrace)](../notetrace/mcp.md): turn it on, wire up Claude Desktop
- [Model Context Protocol setup (NutriTrace)](../nutritrace/mcp.md): turn it on, wire up Claude Desktop
- [Model Context Protocol setup (LiftTrace)](../lifttrace/mcp.md): turn it on, wire up Claude Desktop
- [Model Context Protocol setup (CookTrace)](../cooktrace/mcp.md): turn it on, wire up Claude Desktop
- [Trace tool catalog](trace-tools.md): in-app Trace AI tools (separate mechanism)
- [Federation API](../nutritrace/federation-api.md): the older `/api/v1/*` REST surface that NutriTrace's MCP shares its token model with
