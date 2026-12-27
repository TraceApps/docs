# NutriTrace settings reference

A map of every section in **Settings**, with a one-line explanation and a pointer to the deeper doc where one exists. Settings render in the order below inside the app (`src/routes/Settings.svelte`).

## USER_PREFS vs DEVICE_PREFS

Two categories of settings, treated differently by the sync layer:

- **`USER_PREFS`** (server-synced) travel with your account across every device you log in from. Nutrition prefs, integrations, notifications, goals, body profile, meal names, unit choices. Defined in `src/stores/settings.js:23-77`.
- **`DEVICE_PREFS`** (local-only) stay on the device that set them. They are never sent to the server and never leave `localStorage` / on-device SQLite. Defined in `src/stores/settings.js:80-88`. Only six of them:
    - `appearance` (light / dark / system, depends on this device's lighting).
    - `navStyle` (bottom-nav / sidebar / both; form-factor specific).
    - `sidebarPersistent` (form-factor specific).
    - `disableAnimations` (performance pref tied to device speed).
    - `barcodeFlashlight` (no flashlight on desktop).
    - `biometricLoginEnabled` (Android-only, per-device biometric unlock).
- **Server-admin-only** keys never reach any client (filtered by `server/lib/server-only-keys.js`): OAuth client secrets, SMTP password, API keys stored server-side.

Rule of thumb when adding a new setting: if it makes sense on every device you own, put it in `USER_PREFS`. If it depends on the form factor or hardware, put it in `DEVICE_PREFS`.

## Profile hero

Top-of-page card with your name, nickname and avatar. Deep link: opens `/profile` for editing: name, email, nickname, birthday, gender and, from the next release, **Activity Level** (Sedentary to Extremely Active), which sets the protein target in [Daily Targets](diary.md#daily-targets). Height, weight and target weight are the answers from first-run setup, which also used them with your activity level for the starting calorie goal (Mifflin-St Jeor).

## Appearance

- **Theme** (`appearance`): light / dark / system. `DEVICE_PREFS`.
- **Accent color** (`accentColor`): preset palette plus custom hex. `USER_PREFS`.
- **Navigation style** (`navStyle`): bottom / sidebar / both. `DEVICE_PREFS`.
- **Start page** (`startPage`): which route the app opens to. `USER_PREFS`.
- **Disable animations** (`disableAnimations`): performance pref. `DEVICE_PREFS`.
- **Page banners** (toggle, style, animation): visual polish. `USER_PREFS`.

## Regional and Units

- **Language**: the app's language. The picker lists the languages translated so far; anything not yet translated shows in English. Until you pick one, the app starts in your browser's language when it has it, and English otherwise (from the next release; before, it always started in English). To add or improve a language, see [Translations](../contribute/translations.md).

Date format (US / ISO / EU / natural), time format (12h / 24h), timezone, and **First Day of Week** (`firstDayOfWeek`: Automatic, Monday, Sunday or Saturday). Automatic follows the device's region: Sunday on a device set to the US, Monday in most of Europe. The Diary's week strip, every calendar and the weekday lists (goals and coach targets by weekday, fasting days, the weekly summary day) follow it; a value set for a weekday stays on that weekday. With a day chosen, the weekly summary covers the last whole week; with Automatic it covers the 7 days up to the day it's sent, as before. Unit choices for energy (kcal / kJ), weight, height, circumference, distance, temperature. All `USER_PREFS`. Weigh-ins and measurements keep the unit they were entered in, so changing Weight or Circumference converts your history instead of reading it in the new unit. Days saved on the 1.0 release candidates had no unit with them; from the next release they get the unit you see them in the next time you open the app (on a server without accounts, the browser where you chose your units sets them).

Until you pick them (from the next release), the language, date and time format and energy unit start from the server's [defaults for everyone](#defaults-for-everyone) when an admin set any, and otherwise from your browser's or phone's region: a British browser starts with day-first dates and the 24-hour clock, an Australian one with kilojoules. Opening this page saves nothing: only what you change is yours, and stays when the defaults change. Weight, height, circumference, distance and temperature keep their US defaults until you choose, since goals are saved as numbers in your unit.

## Diary

Comprehensive Diary UI toggles. Nutrition-bar visibility, totals mode (consumed / remaining), macro legend, brand / timestamp / thumbnail visibility, "show all nutrients", quantity prompt on add, portion-size display, per-day notes, activity-section enable, manual-activity policy (`wearable_wins` / `manual_wins` / `additive`), auto-estimate calories, calorie adjust from activity, quick-calories row, unit metadata, warn on unit mismatch. Also: the **meal-name list** (rename / add / reorder your meal slots) and the IF tracker toggles. All `USER_PREFS`.

See [Diary and meal logging](diary.md) and [Activity and Intermittent Fasting](activity-if.md).

## Water

Daily goal (`waterGoalMl`), unit (`waterUnit`: ml / fl oz), **container library** (add / remove containers with capacity), show-in-Diary and show-in-Statistics toggles. All `USER_PREFS`.

## Foods

Sort orders per tab (`foodsSort`, `mealsSort`, `recipesSort`): favorites-first / alphabetical / recently used / most used. Visibility toggles: categories, labels, notes, thumbnails, yesterday meals + collapsed state, saved-list collapsed state. **Barcode beep** (`barcodeBeep`, `USER_PREFS`). **Crop photos** on upload. **Default food visibility** (`defaultFoodVisibility`) sets whether newly-created foods start private / everyone / specific users. **Biometric login** (`biometricLoginEnabled`, `DEVICE_PREFS`, Android-only).

**Nutrition Facts Label → Right Column** (`nutritionFactsColumn`, `USER_PREFS`): **% Daily Value** (default) or **Per 100 g**, which shows each nutrient in 100 g, or 100 ml for drinks, so foods with different serving sizes can be compared. See [Nutrition Facts label](foods.md#nutrition-facts-label).

See [Foods, meals and recipes](foods.md) and [Barcode and Scan Label](scan.md).

## Goals

Calorie goal mode picker (**Fixed** / **Dynamic** / **Adaptive**) plus the Lose / Maintain / Gain factor (0.8 / 1.0 / 1.2). Per-nutrient goals grid. Per-user goal templates. All `USER_PREFS`.

Deep dive: [Goals and Adaptive TDEE](goals.md).

## Body Stats

Reorder / hide the body-stat fields tracked in the Diary (weight, waist, chest, custom). Custom fields defined here render as inputs on the Diary Body Stats card. All `USER_PREFS`.

## Statistics

Chart type, y-axis zero-baseline, average / goal / trend line overlays, include-today, show-empty-days. Reorderable metric chips and hide-metrics list. All `USER_PREFS`.

## Nutrients

Drag-to-reorder every macro and micro, hide the ones you don't want to see, and add custom nutrients (`customNutriments`). The order applies everywhere nutrition renders. All `USER_PREFS`.

## Categories

Food category chips (`foodCategories`). Personal taxonomy for the foods, meals and recipes you create: pick as many as fit in the Food or Meal editor, and the Foods page filters by any of them. `USER_PREFS`.

## Custom Units

User-defined units on top of the built-in mass / volume set (`customUnits`). Handy for household-specific measures ("scoop", "bar", "cookie"). `USER_PREFS`.

## Food Sources

Per-user integrations for food data:

- **Open Food Facts** (OFF) (`offEnabled`, `offSearchLanguage`, `offSearchCountry`, `offUploadCountry`, `offImportPortion`, `offUsername`, `offPassword`). Also the admin-only **local mirror** controls (auto-refresh schedule, Refresh Now) which are saved in server config, not user prefs. See [Open Food Facts](off.md).
- **USDA FoodData Central** (`usdaEnabled`, `usdaApiKey`).
- **Mealie** (`mealieEnabled`, `mealieBaseUrl`, `mealieApiToken`). Token is filtered from client payloads.

See [USDA and Mealie integration](usda-mealie.md).

## AI Assistant

Trace configuration. Enable, provider (Claude / OpenAI / Gemini / OpenAI-compat), API key, model (with `__custom__` slot for models not in the built-in roster), base URL (for `oai-compat`), assistant name (`aiAssistantName`, shared across LiftTrace / CookTrace per the Trace brand rules), goal insights toggle, Smart Log toggle, voice language.

**Test Connection** has its own row (from the next release): run it any time, also against an OpenAI Compatible server that needs no API key (the key is optional there). The setting you fill in last tests on its own once everything it needs is there, and a test only counts for the settings it tested. The OpenAI Compatible base URL works with or without `/v1`, or as the whole `/v1/chat/completions` address.

Provider / model / key are `USER_PREFS`; env-locked when the corresponding server-side env var is set (`AI_PROVIDER`, `AI_API_KEY`, `AI_MODEL`, `AI_BASE_URL`), in which case the UI shows a lock badge and the values are read-only. Provider and Model then show what the server uses, with a model by its name in the picker; a server older than 1.5 doesn't report them, so the values last saved in the app show instead.

See [Trace in NutriTrace + Smart Log](trace.md) and the shared [Trace setup page](../trace/setup.md).

## Wellness

Top-level enable (`wellnessEnabled`), sync range, wellness-metrics selection, workouts enable. Sub-sections:

- **Fitbit** / **Google Health**: legacy Fitbit Web API plus successor Google Health API. Client ID / Secret pair per user. Sync mode / interval / window. See [Fitbit → Google Health migration](google-health.md).
- **Withings**: same shape. See [Withings](withings.md).
- **Garmin**: **How to Connect** picks **Personal API Key** (paste a key from Garmin Connect, optional **Key Expires On**, **Account Region**; once linked: expiry, **Change Date**, **Replace Key**) or **Health API Partner** (OAuth 1.0a, partnership-gated). Each account has its own key. See [Garmin](garmin.md).
- **Health Connect** (Android-only, on-device permissions). **Data Not Allowed Yet** lists the data types NutriTrace can read that the phone hasn't allowed, with **Allow**. See [Health Connect](health-connect.md).
- **LiftTrace** (federation source; `lifttraceOverlapFill` toggle).

See [Wellness and wearables](wellness.md).

## Server Connection (Android)

Android-only, appears when the app is in local mode or when you want to change the server it points at. Server URL, credentials or the server's SSO buttons (they appear as you type the address; SSO here needs a NutriTrace 1.4.0 or later server), connect, manual sync button, log-out from server, disconnect (return to local mode). If the app can't load the server's sign-in options it says so, with **Retry**. Not synced (`DEVICE_PREFS`-adjacent; lives in native prefs).

## Notifications

- **Delivery**: `notifLocalEnabled` (device notifications toggle), `notifPushService` (`apprise` / `gotify` / `ntfy` picker) plus the provider-specific fields (`appriseUrl`, `appriseTag`, `gotifyUrl`, `gotifyToken`, `ntfyUrl`, `ntfyTopic`, `ntfyToken`).
- **Scheduled Reminders**: water (`notifWaterReminders`, `notifWaterInterval`), meal (`notifMealReminders`, `notifMealTimes`), weigh-in (`notifWeighIn`, `notifWeighInTime`), bedtime (`notifBedtime`, `notifBedtimeTime`, `notifBedtimeWindDown`, `notifBedtimeWindDownMin`, `notifBedtimeSmart`).
- **Alerts and Summaries**: goal celebrations (`notifGoalCelebrations`), step goal (`notifStepGoal`), weekly summary (`notifWeeklySummary`, `weeklySummaryDay`, `weeklySummaryTime`), wellness alerts (`notifWellnessAlerts`), workout summary (`notifWorkoutSummary`), sync failures (`notifSyncFailures`).
- **Weekly Summary** comes once a week, on your **Delivery Day** at your **Delivery Time** (the days follow First Day of Week). It goes by push through your Push Service, by email when the server sends email and your account has an address, or both, and its description says which. With email alone, the section shows without Device Notifications or a Push Service (from the next release).

All `USER_PREFS`. On Android, delivery is via native WorkManager (`ReminderWorker.java`); the JS `LocalNotifications` path is disabled via `_USE_NATIVE_WORKER` so notifications survive app kills and reboots (`BootReceiver.java` re-arms after boot).

## Backup and Restore

**Full Backup** (admin only): create, list, download, restore in-place, upload-and-restore, schedule (its time is on the clock of the browser that set it, with the time zone shown, from the next release; see [Scheduled backups](../self-hosting/scheduled-backups.md)). Backups are ZIPs of DB + uploads under `BACKUPS_PATH` (defaults inside the uploads volume). OFF local mirror is deliberately excluded. From the next release a file that isn't a NutriTrace backup, or has a damaged picture, is refused before anything is replaced. From the next release a backup also holds your webhooks and the items deleted from each day, and after a restore the Android app takes the restored days, settings and workouts and drops what the backup doesn't hold. Restored onto a server with another `TOKEN_ENC_KEY` (or `JWT_SECRET`), a webhook's secret can't be read, so its deliveries fail until you make the webhook again.

**Local Full Backup** (Android): offline `.zip` with embedded image files for phone-to-phone transfer with no server involved. From the next release it holds everything: profile, wellness data, workouts, past goals and every setting except API keys and passwords, which other apps could read in the Documents folder; enter those again on a new phone. Restoring adds and brings back, so what you logged since the backup stays and restoring twice adds nothing. A file it can't read changes nothing. On Android 10, Android asks once for access to files.

**Portable JSON export / import** (foods, meals, recipes, diary, activities, fasts and settings, no images). From the next release it leaves out API keys and passwords, and importing into an account that already has data adds nothing twice: what is there already goes back to what the export has, what you logged since stays, and diary entries and meals keep pointing at the right foods. Past goals by date, wellness data and coaching are only in the Full Backup.

**Danger Zone**: **Clear All Data** deletes everything you logged and saved (diary, body stats, foods, meals, recipes, activities, fasts, wellness data, workouts and the Trace chat) and keeps your settings, goals and coaching; **Clear All Settings** puts every preference, credential and API key back to its default and keeps your food and diary data. Neither can be undone. From the next release, Clear All Settings on the web also resets the Android app at its next sync, on screen too; a setting you changed on the phone after the reset, not yet sent, stays as you set it.

**CSV diary export**.

**Waistline import** (see [Migrate from Lose It, Cronometer, Waistline](migrate-other.md)).

**Danger Zone**: wipe diary / foods / all data.

See [env vars](env-vars.md) for backup-schedule env vars.

## Import and Export from other apps

Import diary days from MyFitnessPal, Lose It, Cronometer, or generic CSV. Bulk-import custom foods from JSON or CSV. Preview + per-date conflict policy on every commit.

See [Migrate from MyFitnessPal](migrate-mfp.md) and [Migrate from Lose It, Cronometer, Waistline](migrate-other.md).

## Sharing

Current sharing state summary. Bulk share / unshare foods and meals across specific users on the same instance. Row-level grants live in `food_shares` and `meal_shares`. See the Sharing subsection of [Foods, meals and recipes](foods.md).

## Updates

Update checks are off until you turn them on. The setup wizard asks (**Check For Updates**), and a fresh install contacts nothing on its own until someone says yes; an install that was already running before 1.4.0 keeps checking as it did.

- **Automatically Check for Updates** turns them on or off, **Check Frequency** sets how often (every hour, every 4 hours, every 12 hours, once a day, or Manual Only), and **Check Now** checks at once (in the Android app, even with the toggle off). **Update Channel** picks Stable or Dev.
- **In a browser**, the app never contacts GitHub itself: it asks your server, which asks GitHub for the latest release (when the server's checks are on) and sends nothing about you. Admins see a **Server** panel with the version the server runs, the latest release, and the command to update it. An admin's toggle is also the server's setting.
- **In the Android app**, the phone asks GitHub directly for a new APK, and only once you said yes on that phone, in setup or here. Download and install happen from this page; see [Upgrading the Android app](../mobile/install.md#upgrading).
- `UPDATE_CHECK=off` on the server turns its checks off for good and locks the toggle. See [env vars](env-vars.md#update-checks).

## Diagnostics

500-line in-app ring buffer log viewer. **Verbose diagnostic logging** toggle. Copy / Share / Clear log. Share log file. Share crash report. **Calibration export** dumps the raw wellness-scoring inputs used to produce the last N scores.

While **Diagnostic Mode** is on, the log also records a one-line screen layout snapshot (lines starting with `[viewport]`) at startup, on each page change, when a field gains or loses focus, when the keyboard or browser toolbar changes the visible area, on zoom and rotation, on returning to the app, and when scrolling stops. Each line has the screen, window and page sizes, zoom level, safe-area insets, where the tab bar and Diary's summary bar sit, and the focused field's text size. They exist to diagnose display problems on specific phones, iPhones in particular: turn Diagnostic Mode on, reproduce the problem, then **View logs** and **Copy**. Only sizes and positions are recorded, never what you type.

## Two-Step Sign-In

In Settings > Profile, for accounts that sign in with a password (from the next release). **Set Up Two-Step Sign-In** asks for your password, shows a QR code and key for an authenticator app, turns on after a right code, and shows ten recovery codes once. When on: **New Recovery Codes** and **Turn Off** (each needs your password and a code). Single sign-on accounts are told their provider handles it. Stored on the server, never in `USER_PREFS` or `DEVICE_PREFS`. See [Two-step sign-in](../auth/two-step.md). Linking a sign-in provider under Linked Accounts asks for your password, and the code, first, and a changed email waits for the same check (**Confirm Your New Email**); see [Linking a provider yourself](../auth/oidc.md#linking).

## Sign Out Everywhere

In Settings > Profile, under Security. **Sign Out Everywhere** (from the next release) signs your account out on every other browser and phone after asking; this one stays signed in. Changing your password does the same. API tokens keep working. See [Signing other devices out](../auth/sessions.md#sign-out-everywhere).

## User Management (admin)

Create the initial admin (setup wizard entry). Invites list, revoke invite. User list, per-user delete / role change / password reset, and **Reset Two-Step Sign-In** for someone who has it on (your own password needed). **Require Two-Step Sign-In for Everyone** takes everyone who signs in with a password through setup at their next sign-in (see [Two-step sign-in](../auth/two-step.md#require-it-for-everyone)). **Disable user management** (recovery-token gated) is the escape hatch back to single-user mode.

### Defaults for Everyone

From the next release. What anyone who hasn't chosen their own starts with: **Language**, **Date Format**, **Time Format**, **Energy**, and Open Food Facts **Search Language** and **Search Country**. **Each Device** (the default) leaves it to each browser's or phone's region; food search stays worldwide unless you pick a country. A person's own choice in Regional & Units or Food Sources always wins, and nothing is written into their settings, so changing a default here reaches everyone who still hasn't chosen, invited accounts and ones you add included. The weekly email, push messages and agents (MCP, the public API) use your default for someone who hasn't chosen. The body units (weight, height, circumference, distance, temperature) have no default: goals are saved as numbers in each account's unit. A default set by a `DEFAULT_*` [environment variable](env-vars.md#defaults-for-everyone) shows here, locked. The Android app keeps the last defaults it saw, so they hold offline; in Local mode (no server) the phone's region decides.

## Authentication (admin)

OIDC provider CRUD (Auth0, Authelia, Authentik, Keycloak, Google, Pocket ID, Custom / Generic templates), test-discovery, per-provider **Auto-Link** and **Auto-Register** toggles, admin group claim / value. Password login enable toggle (env-lockable via `OIDC_ENABLE_EMAIL_PASSWORD_LOGIN=0` for SSO-only mode).

## Email / SMTP (admin)

Host, port, TLS toggle, user, pass, from address. Test-email button. Server-side settings; UI fields are env-locked when the corresponding `SMTP_*` env vars are set.

## API Tokens

Under Integrations. From the next release, any signed-in user manages their own tokens; earlier versions show this section to admins only. Federation API tokens: create with name and scopes (`read:foods`, `write:workouts`, `read:me`, ...), list, delete. Hashed with SHA-256 (raw token shown once at creation). See [Federation API](federation-api.md). Creating a token asks for your password, and your two-step code when that's on (an account that only signs in through single sign-on: a sign-in in the last 15 minutes), and when it should expire: in 30 days, 90 days (the default), 1 year, or No Expiry. From the next release; see [API tokens](../auth/sessions.md#api-tokens).

## Support

Next to About. NutriTrace is free and always will be; support is optional and never unlocks anything. Links to Ko-fi and GitHub Sponsors, plus free ways to help: **Star on GitHub**, **Report a Bug** and **Help Translate** (on Weblate). See [Support TraceApps](../support.md).

## About

Version, links, license (AGPL-3.0), credits, and links to the other TraceApps apps.

## Related

- [Environment reference](env-vars.md)
- [First-run Wizard walkthrough](../getting-started/first-run.md)
- [OIDC provider setup](../auth/oidc.md)
