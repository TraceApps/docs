# Settings reference

Every section on the Settings page, what it does, and where to find the deeper docs. Per-user sections apply only to the currently signed-in account. Admin sections apply instance-wide and only appear when the current user has the `admin` role.

Settings is laid out as collapsible cards grouped into **Display**, **Data & Tracking**, **Integrations**, **App**, **Admin**, and **About**. Use the search box at the top to jump straight to a section by name or by any keyword in its `SECTION_KEYWORDS` index.

## Profile (per-user)

Top of the Settings page. Avatar, name, role pill. Tap the card to open **/profile** for account edits: change display name, change password, sign out. **Sign Out Everywhere** (from the next release) signs your account out on every other browser, phone and watch after asking; this one stays signed in. Changing your password does the same. API tokens keep working. See [Signing other devices out](../auth/sessions.md#sign-out-everywhere).

### Two-Step Sign-In

In Settings > Profile, for accounts that sign in with a password (from the next release). **Set Up Two-Step Sign-In** asks for your password, shows a QR code and key for an authenticator app, turns on after a right code, and shows ten recovery codes once. When on: **New Recovery Codes** and **Turn Off** (each needs your password and a code). Single sign-on accounts are told their provider handles it. Kept on the server, not on the device. See [Two-step sign-in](../auth/two-step.md). Linking a sign-in provider under Linked Accounts asks for your password, and the code, first, and a changed email waits for the same check (**Confirm Your New Email**); see [Linking a provider yourself](../auth/oidc.md#linking).

## Appearance (per-user)

- **Theme**: System, Dark, or Light.
- **Accent Color**: 12 preset chips, or a custom color via the HSL/RGB/Hex sheet.
- **Navigation Style**: Bottom Tab Bar, Side Panel, or Both.
- **Persistent Sidebar**: keeps the sidebar mounted on viewports at or above 768px when navigation is set to Sidebar or Both.
- **Start Page**: which page CookTrace opens to (Recipes / Pantry / Diary / Shopping / Settings).
- **Reduce Motion**: dampens transitions and animations.
- **Page Banners**: Off, Gradient, or Animated.
- **Animation Style** (when Page Banners is Animated): Shimmer, Drift, Pulse, or Aurora.

## Regional and Units (per-user)

- **Language**: the app's language: English, Español, Français, Italiano, Svenska or Русский (Italiano and Русский from the next release). Spanish, Italian and Russian cover nearly every screen (from the next release), French about 40% so far; anything not yet translated shows in English. Until you pick one, the app starts in your browser's language when it has it, and English otherwise (from 1.5.0-dev02; before, it always started in English). To add or improve a language, see [Translations](../contribute/translations.md).
- **Date Format**: ISO, US, EU, or natural.
- **Time Format**: 12h or 24h.
- **Measurement System**: Imperial or Metric.
- **Energy**: kcal or kJ (independent of measurement system).

Until you pick them (from the next release), these start from the server's [defaults for everyone](#defaults-for-everyone) when an admin set any, and otherwise from your browser's or phone's region: a British browser starts metric, with day-first dates and the 24-hour clock; an Australian one with kilojoules; a US one as before. Opening this page saves nothing: only what you change is yours, and stays when the defaults change.

## Cooking (per-user)

- **Default Servings**: 1-20, used when adding a fresh recipe.
- **Auto-Add Ingredients to Pantry**: off by default. When on, saving a recipe creates any missing pantry rows for its ingredients.
- **Show Shared Recipes in My Main List**: off by default. When on, recipes shared with you blend into the primary Recipes tab instead of only appearing on Shared.
- **URL Import Engine**: Standard, Enhanced (server required), or Smart (Trace AI required). See [Import](import.md).
- **Enhanced Fallback** (visible when Enhanced is selected): Standard or Smart.
- **Shopping List > Default Grouping**: By Aisle, By Recipe, or Flat.
- **Shopping List > Checked Items**: Sink to Bottom or Hide.

## Household (per-user)

Who you cook for. Each person has a name, **Allergies** (the EU's 14 allergens, which cover the US's nine), **Other Allergies** (any other food, such as corn or kiwi, as strict as an allergen but found by ingredient name only, since labels don't list them), a **Diet** (Vegetarian, Pescatarian, Vegan, Gluten Free, Dairy Free), **Dislikes** (foods, typed one at a time) and the **Home** days they eat with you; none picked means every day. The day toggles work right on each person's card, and the pencil opens the rest.

What it changes:

- Planned servings start at who's home that day: in Plan a Cook, in Build My Week, and when Trace plans a cook. A number you set by hand stays.
- Allergy and diet warnings name the person they're for ("Peanuts · Alex"). On a planned day they count only who's home that day. See [Allergens](recipes.md#allergens).
- Build My Week leaves out what's a problem for someone home that day and ranks lower what someone doesn't like.

The setup wizard asks the same question (**Who Do You Cook For?**), and you can skip it. The household syncs with your account like your other settings. Allergy warnings are a help, not a guarantee: they come from ingredient names and product labels, so always check the packaging.

## Nutrition (per-user)

- **Visible Nutriments**: pick which of the 41 nutriments in the catalog show inline on the Nutrition Facts box and the Pantry details sheet. Everything else still counts toward totals; this is a display filter. The catalog is the nutrients on a real Nutrition Facts label, in the order they appear on one: the US label first, and the EU label for what the US one lacks (that is why Starch sits under Carbs). Selenium, Copper, Manganese, Choline, Iodine, Pantothenic Acid and Starch are included, and Open Food Facts and USDA fill in each one they have a value for.
- **Right Column**: what the Nutrition Facts box's right column shows, **% Daily Value** (default) or **Per 100 g** (Per 100 ml for an item measured by volume), so items with different serving sizes can be compared. One at a time, and it follows your account to your other devices, the same as in NutriTrace. See [Nutrition Facts box](recipes.md#fda-style-nutrition-facts-box).
- **Custom Nutrients**: track anything that is not on a label, such as Omega-3. Tap **Add custom nutrient**, give it a name and a unit (g, mg, mcg, IU, kcal, kJ or %), and it gets a field in the pantry item editor, the item's All Nutrients list and the recipe editor, and a row on the Nutrition Facts box when it has a value. It works the same way as in NutriTrace, and the list follows your account to your other devices. Totals from linked pantry items add custom nutrients up like any other. Removing a custom nutrient hides it; the values already saved on pantry items and recipes stay, and come back if you add the same name again.

## AI Assistant (per-user unless env-locked)

- **Enable Trace AI**.
- **Provider**: Anthropic Claude, OpenAI, Google Gemini, or OpenAI Compatible.
- **Model**: preset dropdown per provider, plus **Custom...** for free-text model IDs.
- **API Key**: saved server-side per user. Optional for OpenAI Compatible, for a server that needs none (Ollama, LM Studio).
- **Test Connection** has its own row (from the next release): run a test any time; the status line says why one failed. The setting you fill in last tests on its own once everything it needs is there.
- **Base URL** (Custom or OpenAI Compatible only): e.g. `http://ollama:11434`, with or without `/v1`, or the whole `/v1/chat/completions` address (from the next release).
- **Assistant Name**: display name for the chat panel (defaults to Trace).
- **Smart Log**: enables the hold-to-record voice input on the chat FAB.
- **Chef Hat**: toggles the chef-hat variant of the TraceFace mascot.
- **Env lock note**: when the operator sets `AI_*` env vars, fields lock and a note surfaces.

Deep dive: [Trace setup](../trace/setup.md).

## NutriTrace federation (per-user)

- **NT URL** and **Access Token**. Save and Test returns "Connected as <username>".
- **Pull foods / Import foods**: bulk-picker to backfill the CookTrace Pantry from your NutriTrace foods.
- **Log-a-cook fanout**: the client wiring for pushing cooked meals into NT's diary is on the roadmap.

Deep dive: [NutriTrace federation](../integrations/federation.md).

## Food Sources (per-user)

Food-lookup sources:

- **Open Food Facts** (OFF): Enable, Search Language, Search Country, Upload Country, and (only for OFF uploads) Account Username and Password.
- **USDA FoodData Central**: Enable and API Key.
- **Barcode Scanner**: Beep on Scan, Auto-Enable Flashlight (web only).

## Server Connection (Android only, per-user)

Only present in the Capacitor build. Set or change the server URL, disconnect, or switch between local (offline) and connected modes. To connect, type the server's address: its SSO buttons appear, along with username and password when the server allows them. SSO here needs a CookTrace server from the next release; with an older one, connect with a password. If the app can't load the server's sign-in options it says so, with **Retry**. See [Mobile modes](../mobile/modes.md).

## Notifications (per-user)

- **Device notifications** master toggle.
- **Push service**: Apprise, Gotify, or ntfy, one active at a time. Includes a **Send Test** button.
- **Apprise URL** and **Apprise Tag**.
- **Gotify URL** and **Gotify Token**.
- **Ntfy URL**, **Topic**, and optional **Token**.
- Per-reminder toggles: Cook Day Reminder, Thaw Alert, Shopping Nudge, Recipe Comments (default on), Weekly Summary.
- **Expiration Digest**: Enable, Days Before (1/3/5/7/14), Delivery Time (`HH:MM` container timezone).

Deep dives: [Apprise](../integrations/apprise.md), [Gotify](../integrations/gotify.md), [ntfy](../integrations/ntfy.md).

## Backup and Restore

- **Full Backup** (admin only, server mode): Create Backup, Upload & Restore, table of existing backups with Download / Restore / Delete.
- **Scheduled Backup** (env-lockable): Cadence Off/Daily/Weekly/Monthly, Time of Day (on the clock of the browser that set it, with its time zone shown under it and the next run beside it, from the next release), Retention Count.
- **Portable JSON Export**: Export JSON (all of your data, without pictures, passwords or keys), Import JSON (adds to what you have). See [Portable JSON export and import](import.md#portable-json-export-and-import).
- **Export Backup ZIP** and **Restore From ZIP** (Android, without a server, from 1.5.0): everything on the phone in one file, pictures and settings included, without keys or passwords. A restore replaces what's on the phone. See [On a phone without a server](../self-hosting/backups.md#on-a-phone-without-a-server).
- **Local Backup Schedule** (Android): device-side, persisted in `localStorage`.
- **Danger Zone**: **Clear All Data** deletes your recipes with their history and comments, pantry items, cook diary, shopping list, cookbooks and Trace chat; settings, credentials, categories, units and Kitchens stay. **Clear All Settings** resets preferences, credentials and API keys, and keeps your data.

Deep dive: [Backups](../self-hosting/backups.md), [Scheduled backups](../self-hosting/scheduled-backups.md).

## Import from Another App

The bulk import card. Drop a Mealie / Mealime / Tandoor / Paprika archive or a CookTrace export. See [Import](import.md), [Migrate from Mealie](migrate-mealie.md).

## Kitchens (per-user)

- **Create Kitchen** with a name.
- Members panel per kitchen: invite by username, remove, per-user **Auto-Share Your Recipes** toggle.

Deep dive: [Kitchens](kitchens.md).

## Diagnostics (per-user)

- **Diagnostic Mode**: doubles the log ring buffer (1000 lines) and captures verbose output.
- **View Diagnostic Logs**: Copy, Share, Clear.
- **Share Log File**: Android only, when Diagnostic Mode is on. Shares the on-disk 7-day rotation.
- **Crash Report**: banner appears when the last session crashed. Share or Dismiss.

## API Tokens

Under Integrations. From the next release, any signed-in user makes their own tokens; earlier versions show the section to admins only. Personal access tokens for the [public API](public-api.md) and [MCP](mcp.md). Creating a token asks for your password, and your two-step code when that's on (an account that only signs in through single sign-on: a sign-in in the last 15 minutes), and when it should expire: in 30 days, 90 days (the default), 1 year, or No Expiry. From the next release; see [API tokens](../auth/sessions.md#api-tokens).

## Users (admin)

- **Enable User Management**: bootstraps an admin account on first turn-on.
- Users list with role, delete, reset password, and **Reset Two-Step Sign-In** for someone who has it on (your own password needed).
- **Require Two-Step Sign-In for Everyone**, which takes everyone who signs in with a password through setup at their next sign-in (see [Two-step sign-in](../auth/two-step.md#require-it-for-everyone)).
- **Invite user** by role and email. Requires SMTP; falls back to a copyable link when SMTP is unset.
- Pending invites table with revoke.

### Defaults for Everyone

From the next release. What anyone who hasn't chosen their own starts with: **Language**, **Date Format**, **Time Format**, **Measurement System**, **Energy**, and Open Food Facts **Search Language** and **Search Country**. **Each Device** (the default) leaves it to each browser's or phone's region; food search stays worldwide unless you pick a country. A person's own choice in Regional & Units or Food Sources always wins, and nothing is written into their settings, so changing a default here reaches everyone who still hasn't chosen, invited accounts and ones you add included. A default set by a `DEFAULT_*` [environment variable](env-vars.md#defaults-for-everyone) shows here, locked. The Android app keeps the last defaults it saw, so they hold offline; in Local mode (no server) the phone's region decides.

Deep dive: [Local users](../auth/local-users.md).

## Authentication (admin)

- **OIDC providers** table with Add via preset (Auth0, Authelia, Authentik, Google, Keycloak, Pocket-ID, Custom).
- Per-provider: issuer, `client_id`, `client_secret` (encrypted at rest), `redirect_uris`, `scope`, `token_endpoint_auth_method`, `admin_group_claim`, `admin_group_value`, `auto_link_verified_email`, `auto_register_new_users`, `is_active`, display name, logo URL.
- **Test discovery** button per provider.
- **Allow Password Login**: toggles password login on or off. Can be env-locked via `OIDC_ENABLE_EMAIL_PASSWORD_LOGIN`.

Deep dive: [OIDC](../auth/oidc.md), [SSO-only mode](../auth/sso-only.md).

## Email (admin)

- SMTP Host, Port, Secure (STARTTLS or SSL), User, Pass, From.
- **Save** and **Send Test Email** to a typed recipient.
- All fields env-lockable via `SMTP_*` env vars; locked fields disable in the UI.

Deep dive: [SMTP](../integrations/smtp.md).

## About

Version, platform tag (PWA or Android), Ko-fi link, description, disclaimer, license (AGPL-3.0).

## Related

- [Env vars](env-vars.md)
- [Trace AI setup](../trace/setup.md)
- [OIDC](../auth/oidc.md)
- [Backups](../self-hosting/backups.md)
