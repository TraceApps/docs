# Trace in NutriTrace + Smart Log

![Trace AI assistant chat with tool-use answers grounded in your diary](../assets/img/nutritrace/05-ai-assistant.png)


Trace is the in-app AI assistant. In NutriTrace it can read your diary, wellness, workouts, body composition, goals, and fasting history through tool use, and it can propose diary entries and new foods for you to review before anything is written. This page covers the NutriTrace-specific role of Trace: the tools it can call, the two propose-and-review flows, voice logging via Smart Log, and the label-scan flow. Provider setup (which LLM, which key, per-user vs env-locked) is shared with CookTrace and LiftTrace and lives on the [shared Trace setup page](../trace/setup.md).

## What Trace can do in NutriTrace

Trace runs a tool-use loop (up to 12 rounds per turn) with a set of NutriTrace-specific tools defined in `src/lib/aiChat.js`. The tools split into three groups.

### Read tools

- **`get_wellness_data`**: steps, calories out, sleep (duration, stages, score, efficiency), heart rate (RHR, HRV, SpO₂), respiratory rate, readiness, stress, skin temp, VO₂ max. Any date range. Sourced from Fitbit / Garmin / Health Connect.
- **`get_body_composition`**: weight, body fat percentage, muscle mass, bone mass, body water, lean/fat mass, visceral fat, vascular age, metabolic age, BMR, nerve health, ECG. Any date range. Sourced from Withings.
- **`get_diary`**: diary items (with brand, notes, per-item notes, day notes) for a date range.
- **`get_meals`**: the user's saved Meals library, a page at a time.
- **`get_workouts`**: workout list for a date range (wearable-synced and manual).
- **`get_activity_log`**: the manual activity log (workouts logged without a wearable).
- **`get_goals`**: the user's calorie and per-nutrient goal grid, plus the mode (Fixed / Dynamic / Adaptive). For a past day or week it uses the goals in effect then, so "how did I do against my goals last month?" compares with the targets you had, not today's.
- **`get_diary_averages`**: trailing averages of any tracked nutrient over N days.
- **`get_logging_streak`**: current and longest logging streak.
- **`get_fasting_history`**: completed and active fasts, streaks, longest.
- **`get_adaptive_tdee`**: the learned TDEE value and confidence percentage.

### Write tools

- **`log_food`**: add a specific known food to a meal on a date.
- **`log_quick_calories`**: add a Quick Calories entry (no persistent food row) to a meal on a date, for a calorie number you give it ("log 200 calories for lunch"). Trace is told never to put its own estimates there; those come on a card.
- **`add_activity_entry`**: log a manual workout.
- **`update_foods`**: rename, translate or tidy foods in your Foods library (name, brand, notes, categories), many in one go; nutrition, portions and photos stay as they are. It finds them with the read tool **`get_foods`** (from the next release).

### Propose-and-review tools

Two tools deliberately don't write anything on their own. They surface a review card in the chat with **Discard** / **Add to Diary** (or **Save to Foods**) buttons so you stay in control.

- **`propose_quick_calories`**: proposes a Quick Calories entry for you to confirm. Common trigger: attach a meal photo and ask Trace to log it. In text it comes when you ask for quick calories ("just add it as quick calories"). Only calories, protein, carbs and fat are kept.
- **`propose_food`**: proposes a reusable food entry (with macros) that you can add to your Foods library, optionally logging it to the diary on the same tap. It is also the card for an estimate you ask for in text ("don't search, just estimate it and log it") and for a food Trace searched for and couldn't find, once you say yes to an estimate; the full nutrition is kept.

These two tools have the strictest system-prompt guardrails. The model is told: calling this tool means "the card was shown", **not** "the food was logged". After calling it, Trace should not claim to have logged anything until you confirm.

A named food you ask Trace to log is still searched in your Foods and Open Food Facts first; a card comes when you ask for an estimate or nothing matches. A question that only asks for the numbers ("how much protein is in a bagel?") gets an answer in the chat. One card is on screen at a time: asking Trace to log another food brings its card in place of the waiting one, and a card you already added, saved or discarded doesn't come back by itself. Ask for it again and Trace's reply gets a **Show Card Again** button: tap it and the same card comes back with its usual buttons. Only the newest such reply has the button, and it goes once you tap it, when another card comes up, when you clear the conversation, or when the chat is loaded again, for example after a reload. Another serving of a food you already saved is logged from your Foods, not saved again.

Each reply lists the steps it took under it, and a tool call the model only wrote out as text is taken out: see [What a reply shows](../trace/setup.md#reply-steps).

### In coaching

For a coach, Trace can look at a client and **draft** targets or a day plan; a card opens the draft in the Targets editor or the Plans builder, where the coach changes anything and sends it. For a client, Trace can explain a recommendation from their coach. Trace never sends a recommendation and never reads the conversation. See [Coaching](coaching.md).

## Sample prompts

To send Trace a photo, tap the image button beside the message box, or paste a screenshot or copied image into the box. Copied text that comes with a picture of itself, such as cells from a spreadsheet, pastes as text.

Trace responds well to natural phrasing. Some prompts that exercise the tool set:

- "What's my average protein this week?"
- "How did I sleep last night?"
- "What was my last fast, and what's my streak?"
- "Log a large latte to breakfast."
- "I ate leftover chili for lunch. Half a serving." (matches your saved Meals)
- "Log this for dinner." (photo attached; triggers `propose_quick_calories`)
- "Don't search, just estimate my aunt's zucchini lasagna, about 300 g, and add it to lunch." (no photo; triggers `propose_food`)
- "Save this as a food called 'homemade granola'." (photo attached; triggers `propose_food`)
- "What's my adaptive TDEE and how confident is it?"
- "How does my HRV this week compare to my baseline?"
- "Which days last month did I have pizza?"

For a question about many days, Trace reads the diary up to a month at a time. If 12 rounds of looking things up aren't enough, it answers from what it found and says what's left.

The system prompt is long and lives in `src/components/ai/Trace.svelte` if you want to see exactly what Trace is told about which tool to use when.

## Smart Log (voice)

Smart Log is press-and-hold voice logging. Hold the Trace FAB on the Diary, speak, release. On Android the transcription uses the **system speech recognizer**; on the browser it uses the **Web Speech API**. Only the transcript reaches your configured LLM; the audio stays on-device.

The transcript is passed to Trace along with a context window that includes your saved Foods, saved Meals, saved Recipes, yesterday's diary rows, and your water containers. Trace matches against those first, splits the utterance into meal slots by keyword (Breakfast, Lunch, custom names you set), and either logs directly or proposes a card for review depending on match confidence and the tool it picked.

Toggles under **Settings → AI Assistant**:

- `quickLogEnabled`: turns Smart Log on. When off, the FAB is a chat-only entry point.
- `smartLogVoiceLang`: the recognizer's language. Auto-detects from the app locale by default.

Meal-slot detection uses your configured meal names from **Settings → Diary → Meal names**, so a custom slot like "Post-workout" is a routing keyword too.

## Scan Label (photo)

Different flow, same LLM pipe. In the food editor, the **Scan Label** button on the Nutrition card lets you photograph a nutrition-facts panel, or pick a photo you already have. The image goes to your configured AI provider (base64 over the AI chat endpoint, 12 MB body limit) and every field it extracts (calories, macros, micros, serving size) is filled in one tap.

Requires a vision-capable model. Claude and OpenAI's vision-tier models work; Gemini's vision models work; for OpenAI-compatible endpoints, use a multimodal model (Llama vision variants, Qwen-VL, and so on).

## Goal Insights

`aiGoalInsights` turns on a proactive analysis of intake vs targets, surfaced from the Trace pane. Trace looks at trailing averages, current goal mode, and any weight trend, and offers observations. Not scheduled reminders; on-demand analysis when you open the pane.

## History and rate limits

Chat history is stored in `ai_chat_history` and reachable via `GET / POST / DELETE /api/ai/history`. The `POST /api/ai/chat` endpoint is wrapped by `aiChatLimit` middleware (60 requests a minute per user, enough for a long answer's rounds) to keep a single user from blowing through your provider budget with a runaway loop.

## Provider setup

Provider (Claude / OpenAI / Gemini / OpenAI-compatible), API key, model, and base URL are handled the same way as CookTrace and LiftTrace: either per-user in **Settings → AI Assistant**, or env-locked at the container. See the shared [Trace setup page](../trace/setup.md) for the full walkthrough, including the model-picker's `__custom__` slot for models not in the built-in roster and how the four provider slots differ in cost and latency.

## Related

- [Trace setup (shared)](../trace/setup.md)
- [Model reference](../trace/models.md)
- [Local LLM providers](../trace/local-llm.md)
- [Foods, meals & recipes](foods.md)
- [Diary & meal logging](diary.md)
