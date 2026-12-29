# Trace tool catalog

## What tools are and why they matter

A **tool** in this context is a function the AI model can decide to call on its own, mid-conversation. When you ask Trace "what can I make from what's in my pantry?", the model doesn't guess. It calls the `get_pantry` tool, gets your actual stock back, then answers using real data. Same for "log a cook of Thursday's pasta", "how many calories yesterday?", or "add tomatoes to shopping": the model picks the right tool, fires it, reads the result, and writes the reply grounded in what it saw.

This is called *function calling* in OpenAI's terminology, *tool use* in Anthropic's. Same idea. The practical effect: Trace answers are grounded in your live app state instead of made up from the model's training corpus. It can also mutate state, log a cook, add a pantry row, plan a meal, so the assistant becomes a hands-on second UI rather than a chatbot.

All four TraceApps (CookTrace, LiftTrace, NoteTrace, NutriTrace) expose tool schemas to Trace. Per-app catalogs follow.

## About this page

Every tool Trace can call, across the apps, one table per app. Use this when you are writing prompts, debugging a "Trace refused to do X" report, or wondering whether an app can do a thing conversationally.

**About the columns:**

- **Tool** is the exact `name` the model sees. Registered under `export const TOOLS` in each app's `src/lib/aiTools.js` (or `src/lib/aiChat.js` on older apps).
- **Purpose** is the one-line description the model reads at call time.
- **Args** lists parameter names; `*` marks required.
- **Returns** describes the shape Trace gets back, so you can predict how it will phrase the reply.

## CookTrace

Twenty-one tools; the biggest surface of the four. Read tools return recipe, pantry, diary, shopping-list, and cookbook state. Write tools log a cook, plan a cook, add pantry rows, add shopping items, import a recipe from a URL, and create a recipe from scratch.

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `get_recipes` | Recipe library with pantry-match ratio, page by page | `query` (name, description, tags and ingredients), `category`, `favorite`, `limit` (per page, up to 100, default 100), `offset` | `count` (every match), `offset`, `returned`, `next_offset` (null on the last page), `complete`, and `recipes[]` (id, name, servings, times, rating, favorite, cook count, category, tags, allergens, pantry_match; `matched_ingredients` when an ingredient matched). Recipes matched by name, description or tag come before ingredient-only matches. |
| `read_recipes` | Several recipes in full in one call, to go through many | `ids*` (up to 25) | `recipes[]` as `get_recipe`, about 16,000 characters per call; `not_read` lists ids for another call, `not_found` ids that are gone, `failed` recipes that couldn't be read just now with why, and a recipe too big to share a call says `too_long` (read it with `get_recipe`) |
| `list_recipe_categories` | Categories the user has defined | none | Name, slug, color, recipe count per category |
| `get_recipe` | One recipe, full detail | `id*` | Grouped ingredients, steps, tools, tags, allergens (`contains`, `traces`), per-serving nutrition |
| `get_recipe_history` | A recipe's [versions](../cooktrace/recipes.md#history), oldest first | `id*` | Each version's number, name, date, what changed, and the cooks made from it with their ratings |
| `get_pantry` | Pantry inventory | `in_stock_only`, `query`, `category` | Rows with brand, in_stock, quantity, unit, expiry, nutrition |
| `list_pantry_categories` | Pantry categories | none | Name, slug, icon per category |
| `find_recipes_from_pantry` | "What can I cook tonight?" | `min_ratio` | Recipes ranked by have/need ratio |
| `get_diary` | Past and planned cooks | `from*`, `to*` | Date, kind (`cooked` or `planned`), recipe, meal_type, rating |
| `get_shopping_list` | Current shopping list | none | Name, quantity, unit, aisle, checked, recipe link |
| `get_cookbooks` | Cookbook collections | none | Id, name, recipe_count, smart_filter |
| `get_cookbook` | One cookbook with its recipes | `id*` | Cookbook plus resolved recipe list |
| `log_cook` | "I cooked this" | `recipe_id*`, `date`, `notes`, `meal_type`, `rating` | Updates last_cooked_at + cook_count |
| `plan_cook` | "Plan tacos for Friday" | `recipe_id*`, `date*`, `notes`, `meal_type`, `servings` (left out: who's home that day from your household, or the recipe's own), `any_day` (plan it for any day of the week `date` falls in) | Creates a `planned` diary entry |
| `add_to_shopping` | Add one or more items | `items*` (array of `{name, quantity?, unit?, aisle?}`) | Auto-links to pantry rows by name |
| `add_to_pantry` | New pantry item or update by name | `name*`, `in_stock`, `quantity`, `unit`, `brand`, `notes` | Pantry row id |
| `set_pantry_density` | Volume-to-weight conversion | `pantry_id*`, `g_per_cup*` | Enables cross-family nutrition calc |
| `set_pantry_stock` | "I'm out of butter" | `pantry_id*`, `in_stock*` | Boolean flip |
| `update_pantry_items` | Rename, translate or tidy pantry items, many at once (from the next release) | `items*` (array of `{pantry_id*, name, brand, notes, category_id}`, up to 100; only the fields given change) | `changed` (each item's old and new name) and `failed` |
| `add_to_cookbook` | Add recipes to a regular cookbook | `cookbook_id*`, `recipe_ids*` | Updated recipe list |
| `import_recipe_from_url` | Scrape schema.org/Recipe | `url*`, `add_to_pantry`, `apply_tags` | New recipe id in the library |
| `create_recipe` | Dictated or photo-imported recipe | `name*`, `ingredients*`, `steps*`, plus optional metadata | New recipe id |

## LiftTrace

Twenty-one tools spanning read and write across workouts, exercises, programs, PRs, body stats, progress photos, cardio, and coaching. Read tools surface diary, exercise catalog, active + saved programs, personal records, body-stat time series, progress photo dates, cardio sessions, weekly rollups, and coach prescriptions. Write tools log a full workout, drop a single exercise onto today's diary, append a set to a workout in flight, log a cardio session, log a body-stat measurement, load a template into a diary day, switch the active program, or (for coaches only) prescribe a workout to a client.

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `get_workouts` | Workouts with completed sets, per-exercise volume, and top set, newest first | `date_from`, `date_to`, `exercise_name`, `limit` (per page, up to 50, default 25), `offset` | Shaped workout rows; default window is the last 30 days, reaching as far back as the log goes. Past one page: `count`, `offset`, `returned`, `next_offset`, `complete`, `more` and `workouts[]` (offline, a `note` when only part could be read) |
| `get_workout` | One workout in full detail by id, including coach feedback | `id*` | Every set, notes, coach feedback, program context |
| `get_exercises` | Search the exercise catalog (wger, free-exercise-db, exercisedb variants, custom) | `query`, `muscle`, `equipment`, `source`, `limit` | Compact rows with id, name, muscles, equipment, source |
| `get_exercise` | One exercise's full detail plus similar exercises | `id`, `name` (id wins if both) | Description, instructions, muscles, equipment, up to 5 similar |
| `get_programs` | User's program library, marking the active one | none | Id, name, goal, template count, weeks, is_active |
| `get_program` | One program with every template laid out | `id*` | Templates with target sets/reps/load/RPE/tempo/rest, per-week overrides |
| `get_active_program` | The currently active program in full | none | Same shape as `get_program`; `{ active: false }` if none |
| `get_prs` | Personal records with e1RM, highest first | `exercise_name`, `date_from`, `date_to`, `limit` (up to 100, default 20), `offset` | Top weight, top reps at that weight, estimated 1RM per exercise. Past one page: `count`, `offset`, `returned`, `next_offset`, `complete`, `more` and `records[]` |
| `get_body_stats` | Body stats over time (weight, body_fat, any tracked measurement) | `stat`, `date_from`, `date_to` | Time series plus first/last/min/max/change summary when a single stat is queried |
| `get_progress_photos` | Progress photos in a date range: how many, on which dates, and the weight logged that day. Metadata only: Trace never sees the images (attach one to a message for that) | `date_from`, `date_to` (default the last 365 days) | `count`, `days_with_photos`, `first`, `latest`, and `entries[]` (date, photos, weight and its unit when logged that day) |
| `get_cardio` | Logged cardio sessions in a date range. Cardio isn't part of `get_workouts`, so Trace checks here for conditioning and weekly load | `date_from`, `date_to` (default the last 30 days), `activity` (case-insensitive filter) | `cardio_enabled` (reads work with **Track Cardio** off), `count`, `total_minutes`, `by_activity` (sessions and minutes per activity), and `sessions[]` (date, activity, duration_min, distance and its unit, avg_hr, notes) |
| `get_stats_overview` | Snapshot over a window: workouts done, streaks, weekly volume + frequency, muscle balance, top PRs | `range` (`7d`\|`30d`\|`90d`\|`1y`\|`all`) | Rollup object; default range `30d` |
| `get_coach_prescription` | Coach-prescribed workout for a given date if the user has a coach | `date` (default today) | `{ prescribed: false }` or the prescription record, with the client's answer (waiting or accepted). Trace doesn't load one the client hasn't accepted. |
| `log_workout` | Commit a full workout to the diary for a date | `date*`, `exercises*`, `name`, `duration_min` | Workout id, exercises_logged, sets_logged, total_volume |
| `add_exercise_to_diary` | Quick-add one exercise to a diary day with no sets yet | `exercise_name*`, `date` | Workout id, exercise_added_id, position |
| `log_set` | Log a single set to an exercise already in a workout: into its next planned set still to do, else added after them | `workout_id*`, `weight*`, `reps` (or `duration_sec` for a timed exercise such as a plank, or from the next release `duration_l_sec` and `duration_r_sec` for a hold timed per side), `exercise_id` or `exercise_name`, `rpe`, `warmup`, `completed` | Set id, position, workout total volume |
| `log_cardio` | Log a cardio session (runs, rides, rowing, walking, swimming); never `log_workout` or `log_set` for these. Refused while **Track Cardio** (Settings > Workout) is off on this device, offline too | `activity*`, `duration_min*` (whole minutes), `distance`, `distance_unit` (`km`\|`mi`, default `km`), `avg_hr`, `notes`, `date` (default today) | Cardio row id, date, activity, duration_min |
| `log_body_stat` | Record a body-stat measurement for a date; merges with existing | `stat*`, `value*`, `unit`, `date`, `note` | Stats row id, stat, value, unit, date |
| `start_workout_from_template` | Load a template into a diary day, planned as the Diary's Load Workout plans it | `template_id` or `template_name`, `date` | Workout id, exercises_loaded, from_template |
| `set_active_program` | Switch the user's active program | `program_id` or `program_name` | New active_program_id, previous_active_program_id, name |
| `add_coach_prescription` | COACH ONLY. Prescribe a workout template to a client who accepted them as coach; the client accepts or declines it in the Diary | `trainee_id*`, `template_id*`, `target_date*`, `notes` | prescription_id, trainee_id, template_id, target_date |

Every write tool that takes a date (`log_workout`, `add_exercise_to_diary`, `log_cardio`, `log_body_stat`, `start_workout_from_template`, `add_coach_prescription`) refuses a date more than 60 days before or after today until you confirm it, and Trace then sends `date_confirmed`. Read tools check their own ranges: a range that ends in the future stops at today, and when a range Trace picked comes back empty but the default window doesn't, Trace gets the default window with today's date, so a model that guessed the wrong year doesn't tell you a lift isn't in your log. In `log_workout` and `log_set`, a timed exercise (plank, wall sit, dead hang, carry) takes `duration_sec` instead of `reps`.

LiftTrace also keeps **Smart Log**, a hold-to-record UI on the Trace FAB (not a Trace tool) that parses natural-language workout entries (`bench 3x5 @ 225, squats 5x5 @ 315`) client-side with the `smartLogWorkout.js` parser, matches exercises against the user's library, and pre-fills a review modal. Faster than a tool round-trip for the common case; the user commits by tapping Save.

## NoteTrace

Fifteen tools for finding, creating, and changing notes. They're defined once in `server/lib/note-tools.js` and shared with NoteTrace's [MCP endpoint](../notetrace/mcp.md), so Trace and external agents follow the same rules: a view-only shared note can't be changed, a [Read Only](../notetrace/features.md#editor) note's title, text and items can't be changed (its items can still be ticked), and only a note's owner can set its reminder or move it to the trash. Tools run against the same notes API as the app, so they work offline in Android local mode.

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `search_notes` | Full-text search over titles, text, checklist items, voice note transcripts, and image text; or every note in a view or label when `query` is empty, page by page | `query`, `label`, `view` (`notes`\|`archive`\|`trash`\|`reminders`), `limit` (per page, up to 50, default 10), `offset` | `count` (every match), `offset`, `returned`, `next_offset` (null on the last page), `complete`, and `notes[]` (id, title, kind, a text preview or up to 8 open items with the checked count, labels, pinned, archived, read_only, reminder, updated_at; with a query, `matches`: up to 3 passages where the words appear) |
| `read_notes` | Several notes in full in one call, to go through many | `ids*` (up to 25) | `notes[]` as `get_note`, about 16,000 characters per call (a long note's text is cut at 8,000 and ends in "…(truncated)"); `not_read` lists ids for another call, `not_found` ids it can't find, `failed` notes that couldn't be read just now (offline, say) with why, and a note too big to share a call says `too_long` (read it with `get_note`) |
| `get_note` | One note in full | `id*` | Title, Markdown text or every item with its checked state and due date, labels, color, pinned, archived, read_only, trashed, reminder, sharing, dates, image text, voice note transcripts |
| `list_labels` | Labels with note counts | none | `labels[]` (name, number of notes) |
| `list_reminders` | Notes with reminders, soonest first | `upcoming_only` | `reminders[]`: note summaries (as `search_notes`), each with the next time it fires and its repeat |
| `list_tasks` | The user's tasks: open items with a due date, plus every open item on checklists set to Show in Tasks; dated first (soonest first), then undated | `due_by` (YYYY-MM-DD), `include_undated` (default true, or false when `due_by` is set), `limit` (up to 100, default 40), `all_checklists` (every open item, shopping lists included) | `count` and `tasks[]` (text, due, note_id, list) |
| `create_note` | Create a text note or a checklist | `title`, `text`, `kind` (`text`\|`checklist`), `items`, `labels`, `color`, `pinned`, `show_in_tasks` (checklists) | `ok` and the new note, as `get_note`. Labels are matched by name and created when missing. |
| `update_note` | Change the title, replace the text, or change color, pinned, archived, or Show in Tasks; make a note Read Only | `id*`, `title`, `text`, `color`, `pinned`, `archived`, `show_in_tasks` (checklists), `read_only` (true only: only the user can turn it off) | `ok` and the updated note. The previous text is kept in version history. |
| `append_to_note` | Add to the end: a paragraph on a text note, one item per line on a checklist | `id*`, `text*` | `ok` and the updated note |
| `add_checklist_items` | Add items to a checklist | `id*`, `items*`, `due` (YYYY-MM-DD, for every new item) | `ok`, how many were added, and the updated note |
| `check_checklist_item` | Check or uncheck an item found by its text (exact match first, then the only item containing the text) | `id*`, `item*`, `checked` (default true) | `ok`, the item's text, and its new state; an error when no item or more than one matches |
| `set_due_date` | Set or clear a checklist item's due date, found by its text (as `check_checklist_item`) | `id*`, `item*`, `due` (YYYY-MM-DD), `clear` | `ok`, the item's text, and its due date (null when cleared) |
| `set_reminder` | Set or clear a reminder | `id*`, `at` (`2026-09-20T09:00` in `time_zone`, or ISO with an offset), `repeat` (`daily`\|`weekly`\|`monthly`\|`yearly`), `clear`, `time_zone` (IANA, like `America/New_York`) | `ok` and the reminder (next time, repeat), or `cleared`. Owner only. |
| `set_labels` | Replace a note's labels by name | `id*`, `labels*` (empty removes all) | The labels now on the note |
| `move_to_trash` | Move a note to the trash (restorable for 30 days) | `id*` | `ok` and the trashed note's title. Owner only. |

Every message includes the user's local date, time, and time zone, so "tomorrow at 9" becomes the right `at`, read in the device's time zone. When Trace is set by environment variables, each request goes through the server's `/api/ai/relay`, which adds the key and the configured model; the tools still run on the device. When Trace rewrites a note's text (`update_note` with `text`), the text it replaces is always saved as a restore point. One answer can take up to 12 rounds of tool calls, enough to page through a search and read the notes in batches; if they run out, Trace answers from what it found and says what it didn't get to.

NoteTrace's editor actions (Tidy Up, Expand, Summarize, Make a Checklist, Custom Instruction) and voice note transcription are separate single requests, not tools. See [Trace in NoteTrace](../notetrace/trace.md).

## NutriTrace

Eighteen tools covering diary reads, wellness reads, and structured writes. The `propose_*` tools are review paths, from a photo or in text; they display a card the user must confirm before anything writes.

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `get_wellness_data` | Wearable metrics (steps, sleep, HR, HRV, readiness, VO2) | `from*`, `to*` | Daily rows across enabled sources |
| `get_body_composition` | Withings scale data | `from*`, `to*` | Weight, body fat %, muscle mass, visceral fat, ECG, segmental |
| `get_diary` | One date's diary, or every day of a range | `date*`, `to` (last day of a range, up to 31 days a call) | Meals, items, nutrition, water, day notes, activities. With `to`: `days[]`, `days_with_nothing_logged` (counted, not listed), `complete`, `next_from` (where the rest starts) and `more`, about 16,000 characters a call |
| `get_foods` | The Foods library with ids, page by page (from the next release) | `query` (name or brand, accents aside), `offset` | `count`, `offset`, `next_offset` and `foods[]` (100 a page): id, name, brand, categories, notes |
| `update_foods` | Rename, translate or tidy foods, many at once (from the next release) | `items*` (array of `{food_id*, name, brand, notes, categories}`, up to 100) | `changed` (each food's old and new name) and `failed`. Nutrition, portions and photos stay as they are. |
| `get_meals` | Saved Meals and Recipes library, page by page | `query`, `offset` | `count` (every match), `offset`, `returned`, `next_offset`, `complete`, `more` and `meals[]` (50 a page, meals then recipes, by name): items, totals, notes |
| `get_workouts` | Wearable-synced workouts | `from*`, `to*` | Name, duration, distance, HR, GPS availability |
| `get_goals` | Nutrition and wellness targets | none | Calorie, macro, nutrient targets |
| `add_activity_entry` | Log a manual exercise | `name*`, `kcal*`, `date`, `duration_min`, `distance`, `source`, `met`, `is_template` | Diary Activity row |
| `get_diary_averages` | Averages over N days | `days*` | Averages, days_logged/period_days, weight change |
| `get_logging_streak` | Consecutive-day streak | none | `streak_days`, `streak_start`, `streak_end`, `today_logged` |
| `get_fasting_history` | Intermittent fasting history | `days` | Last N fasts plus summary stats |
| `get_adaptive_tdee` | Learned TDEE from 35-day regression | none | `ready`, `tdee`, `trendKgPerWeek`, `confidence`, `daysAvailable` |
| `log_food` | Log a real food with full nutrition | `food*`, `meal*`, `portion`, `unit`, `quantity`, `date` | Logged / candidates / no_match / error |
| `log_quick_calories` | Kcal-only diary row (Fitbit / MFP style) | `meal*`, `kcal*`, `name`, `protein_g`, `carbs_g`, `fat_g`, `date` | Diary row id |
| `propose_quick_calories` | Estimated Quick Calories (a meal photo, or a text ask for quick calories), user must confirm | `name*`, `nutrition*`, `meal`, `date`, `serving_grams`, `serving_size` | Review card shown; nothing logged yet |
| `propose_food` | Estimated food (a photo, an estimate asked for in text, or a food the search couldn't find), user must confirm | `name*`, `nutrition*`, `brand`, `portion`, `unit`, `notes` | Review card shown; nothing saved yet |
| `get_activity_log` | Manually-logged activities | `from*`, `to*` | Name, kcal, duration, distance, source per entry |

### NutriTrace coaching

Offered only to people in coaching: the coach tools to anyone with the Coach role (or an admin who coaches), the client tool to anyone with a coach, a request or a past coach. None reads the conversation between a coach and a client, and none sends a recommendation: the `draft_*` tools prepare a draft the coach opens, reviews and sends. See [Coaching](../nutritrace/coaching.md).

| Tool | Purpose | Args | Returns |
|------|---------|------|---------|
| `get_coaching_clients` | A coach's active clients | none | Id, name, last logged day, last 7 days on target |
| `get_client_summary` | One client's last 7 days, targets and context | `client_id*` | Days vs targets, targets, calorie mode, adaptive TDEE, weights, meal names |
| `get_client_foods` | Search a client's (or the coach's own) foods and recipes | `client_id*`, `query`, `mine` | Id, kind, name, brand, portion, calories and macros |
| `draft_targets` | Draft recommended targets (not sent) | `client_id*`, `calories`, `protein_g`, `carbs_g`, `fat_g`, `mode`, `note` | A draft card: Open in Targets |
| `draft_day_plan` | Draft a day plan from catalog items (not sent) | `client_id*`, `date*`, `meals*`, `note` | A draft card with the day's totals: Open in Plans |
| `get_coach_recommendations` | A client's recommendations, to explain them | `status` | Kind, status, note, contents (targets, plan meals and totals, meal or recipe) |

## Tool-use loop

Every app caps the tool-call loop at **12 rounds** per user message, in `_callClaudeWithTools`, `_callOpenAIWithTools`, `_callGeminiWithTools` and, where Trace's tools run through the server, `callAIProxy`. That's enough to page through a list and read in batches. When the rounds run out, Trace sends one last request with the tools turned off, so it answers from what it found and says what's left. It does the same sooner once the tool answers add up to about 300 kB; calls past that in the same round aren't run, and the model is told so. Through the server, LiftTrace and NutriTrace also wrap up before a request would pass the server's 60 messages. A CookTrace recipe import that runs out of rounds stops and says how many recipes it saved.

Tool execution stays **client-side** even when the server-side AI proxy is in use (`AI_ENABLED=1` env-locked mode; CookTrace and NoteTrace through `/api/ai/relay`). The proxy relays messages and returns tool-call requests; the client executes each tool against the user's local database and UI state, then loops. This keeps the API key on the server without giving the server write access to the user's data.

## Working with tools when writing prompts

- **Read tools accept date ranges** (`from` / `to` in `YYYY-MM-DD`). Ask "what did I cook last week?" and Trace will call `get_diary` with the appropriate range.
- **Write tools are single-round.** A follow-up question like "and log two more" needs an explicit prompt; Trace does not batch writes speculatively.
- **`propose_*` on NutriTrace does not log.** If Trace says "I logged X" after calling `propose_food` or `propose_quick_calories`, that is a hallucination; the actual entry is only added after the user taps **Add to Diary** or **Save & Add to Diary** on the review card.
- **Trace can call several tools in one round.** A question that needs more lookups ("compare last week to this week", "go through all my recipes") takes more rounds: Trace gets each answer, then decides what to look up next, up to 12 rounds.

## Not to be confused with MCP tools

The tools on this page are what NutriTrace's built-in **Trace AI** (the in-app assistant) can call. NutriTrace also exposes a completely separate set of tools via the **Model Context Protocol** for *external* AI clients like Claude Desktop, Cursor, and Codex — those talk to `/api/mcp` over HTTP and don't share code with Trace. Different mechanism, different tool schemas, different auth model (bearer scopes instead of in-app AI settings).

See the dedicated [MCP tool catalog](mcp-tools.md) for the external-agent side.

## Related

- [Setting up Trace](../trace/setup.md)
- [Cloud providers](../trace/cloud.md)
- [Local LLMs](../trace/local-llm.md)
- [Model list and Gemini retirement remap](../trace/models.md)
- [MCP tool catalog](mcp-tools.md) — external agents (Claude Desktop, Cursor, Codex)
