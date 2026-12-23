# NutriTrace env vars (app-specific)

This page lists **NutriTrace-specific** environment variables (the ones that only apply to NutriTrace, or that behave differently here than in the other Trace apps). For the shared cross-app env vars (`DB_PATH`, `PORT`, `BASE_URL`, `JWT_SECRET`, `INSECURE_COOKIES`, `LOG_LEVEL`, `MAX_SESSION_HOURS`, SMTP, OIDC, Docker Secrets pattern), see [Environment reference](../self-hosting/env-vars.md).

Anything on this page can also be supplied via the `<NAME>_FILE=/run/secrets/...` pattern (`server/docker-entrypoint.sh` reads the file and exports the value before Node starts).

## Federation API

| Var | Default | Purpose |
|---|---|---|
| `API_RATE_LIMIT_PER_MIN` | `60` | Requests per minute per federation-API bearer token. Middleware in `server/middleware/bearer-auth.js`. Applies to MCP tokens too. |

## Model Context Protocol (MCP)

Three independent switches, each guarding a bigger surface. Off by default; the endpoint returns 404 until `MCP_ENABLED=1`. Every change to them needs a container restart. See the [MCP setup guide](mcp.md) for the full setup path.

| Var | Default | Purpose |
|---|---|---|
| `MCP_ENABLED` | `0` | Turns on `/api/mcp` and registers the 14 read tools. Tokens still need the `mcp:read` scope. |
| `MCP_WRITE_ENABLED` | `0` | Registers the 6 additive log tools (`log_food`, `log_external_food`, `log_water`, `log_meal`, `log_body_stat`, `log_diary_batch`). Tokens need `mcp:write`. |
| `MCP_DESTROY_ENABLED` | `0` | Registers the 8 destructive tools (`delete_diary_entry`, `edit_diary_entry`, `create_food`, `create_meal`, `update_meal`, `delete_meal`, `update_food`, `delete_food`). Tokens need `mcp:destroy`, AND every call must include `confirm: true`. |
| `PUBLIC_API_ENABLED` | `0` | Turns on the read routes of the [public REST API](public-api.md) (`/api/v1/diary`, `/goals`, `/meals`, `/steps`, `/body-composition`, `/profile`). Tokens need `mcp:read`. |
| `PUBLIC_API_WRITE_ENABLED` | `0` | Also turns on its write routes (log food, water, a meal, body stats). Needs `PUBLIC_API_ENABLED`; tokens need `mcp:write`. |
| `ALLOWED_ORIGINS` | — | Comma-separated list of browser Origins allowed to call `/api/mcp`. Server-to-server clients (Claude Desktop's HTTP bridge etc.) send no Origin header and always pass, so most self-hosters leave this empty. `*` is refused by design (DNS-rebinding defense). |

## AI Assistant (env-lock)

Setting any of these locks the corresponding UI field for all users. UI shows a lock badge. Read in `server/ai.js` / `server/routes/ai.js`.

| Var | Purpose |
|---|---|
| `AI_ENABLED` | `true` auto-enables Trace for every user. Users can still turn it off per-user unless combined with the other vars below. |
| `AI_PROVIDER` | `claude` / `openai` / `gemini` / `oai-compat`. |
| `AI_API_KEY` | Provider API key. Required for `claude`, `openai` and `gemini`; optional for `oai-compat`, for a server that needs none (Ollama, LM Studio). |
| `AI_MODEL` | Model id. **Required** when `AI_PROVIDER=oai-compat`; optional otherwise (defaults to the provider's current recommended model). |
| `AI_BASE_URL` | Endpoint URL. **Required** when `AI_PROVIDER=oai-compat` (Ollama, LM Studio, LocalAI, vLLM, llama.cpp, DeepSeek, Groq, Together, Mistral, OpenRouter, and so on). From the next release it works with or without `/v1` on the end, or as the whole `/v1/chat/completions` address. |

When any AI env var is set, the server proxies AI calls; the API key never touches the browser. Without env-lock, the browser calls the provider directly with the user's own key.

## Open Food Facts (OFF) local mirror

Read in `server/lib/off-local.js`.

| Var | Purpose |
|---|---|
| `OFF_LOCAL_DB` | In-container path to the Parquet or DuckDB file (e.g. `/data/off-mirror/off.parquet`). Presence enables the mirror. |
| `OFF_LOCAL_ONLY` | `1` (or `true`) = air-gap; refuse the public OFF API entirely. Empty, `0`, `false`, `no` or `off` is off. |
| `OFF_LOCAL_URL` | Override the download source. Defaults to the Hugging Face `food.parquet`. |
| `OFF_LOCAL_COUNTRIES` | From the next release. Keep only the products sold in these countries when the mirror downloads (a regional mirror): Open Food Facts country names or tags, comma-separated, such as `United States` or `en:united-states,en:canada`. For one country the file is about a tenth of the size and searches are much faster. Empty keeps the whole world. |
| `OFF_LOCAL_FILTER_MEMORY` | From the next release. Memory cap for the regional filter step, such as `1GB`. Default `2GB`; the rest spills to disk beside the mirror. |
| `OFF_LOCAL_DB_HOST_PATH` | Compose-only var used as the host side of the bind-mount default (`${OFF_LOCAL_DB_HOST_PATH:-./off-mirror}:/data/off-mirror`). |

See [Open Food Facts](off.md) for the full walkthrough (~7-8 GB download, refresh schedule, ODbL banner).

## Wellness (Fitbit / Google Health / Withings / Garmin)

**None.** All wellness integrations are configured **per user**, not via env vars. Each user pastes their own Client ID / Secret pair for the wearable they use, because Fitbit / Google Cloud / Withings / Garmin all issue credentials per developer account rather than per app instance; for Garmin, most people paste a Personal API Key instead ([Garmin](garmin.md)). Callbacks are handled at `/api/wellness/<provider>/callback` and secrets and keys are AES-GCM encrypted at rest with `TOKEN_ENC_KEY`. The Garmin Personal API Key needs outbound HTTPS to `personal.connectapi.garmin.com` (and honors `HTTPS_PROXY`), no inbound callback.

See [Wellness and wearables](wellness.md), [Fitbit → Google Health migration](google-health.md), [Withings](withings.md), and [Health Connect](health-connect.md).

## USDA and Mealie

**None.** Both are per-user under **Settings → Food Sources**. USDA needs a free `api.data.gov` key; Mealie needs the base URL of your running Mealie plus a personal API token. See [USDA and Mealie integration](usda-mealie.md). A Mealie or CookTrace on your own network works for every account.

## Images from a link

| Var | Default | Purpose |
|---|---|---|
| `ALLOW_PRIVATE_IMAGE_URLS` | unset | Lets every account have a food, meal, or profile photo downloaded from a link on your own network. An admin may; other accounts, and a single-user install (which has no sign-in), only with this set. Images from your saved CookTrace or Mealie never need it. Only real images are kept. |

## Update checks

| Var | Default | Purpose |
|---|---|---|
| `UPDATE_CHECK` | unset | `off` (or `0`, `false`, `no`) stops the server asking GitHub about new releases for good, whatever **Settings → Updates** says, and locks that setting. Unset, the setting decides. |

Update checks are off on a fresh install until someone says yes: the setup wizard asks, and an admin can change it later in **Settings → Updates**. An install that was already running before 1.4.0 keeps checking, as it did before. When checks are on, the server asks `api.github.com` for the latest release at most once a day (**Check Now** asks at once), and nothing about you or your data is sent. Browsers never contact GitHub themselves: they ask your server. The Android app asks GitHub directly for a new APK, and only once you said yes on that phone; `UPDATE_CHECK` doesn't reach it. Read in `server/lib/update-check.js`.

## Defaults for everyone

From the next release. What anyone who hasn't chosen their own starts with; each one set is locked in Settings > Users > [Defaults for Everyone](settings.md#defaults-for-everyone). Without them, each device's region decides. Values match without regard to case, and a language with a region (`fr-CA`) is its language. An unknown value is ignored, with a warning in the log. There are no defaults for the body units: goals are numbers in each account's unit.

| Var | Values |
|---|---|
| `DEFAULT_LANGUAGE` | `en` \| `fr` \| `de` \| `es` \| `it` \| `ru` \| `nb` \| `sv` |
| `DEFAULT_DATE_FORMAT` | `ISO` \| `US` \| `EU` \| `natural` |
| `DEFAULT_TIME_FORMAT` | `12h` \| `24h` |
| `DEFAULT_ENERGY_UNIT` | `kcal` \| `kJ` |
| `DEFAULT_OFF_SEARCH_LANGUAGE` | `en`, `fr`, `de`, `es`, `it`, `pt`, `nl`, `pl`, `ru`, `uk`, `ja`, `zh`, `ar`, `ko` |
| `DEFAULT_OFF_SEARCH_COUNTRY` | `World`, or a country as Settings > Food Sources lists it (`United Kingdom`) |

## Full Backup schedule

Setting any of these puts the container in "env-configured backup" mode; the admin UI shows the schedule as read-only. Read in `server/routes/full-backup.js`.

| Var | Purpose |
|---|---|
| `BACKUPS_PATH` | Directory for full-backup ZIPs. Defaults to `${UPLOADS_PATH}/backups` (inside the uploads volume). |
| `BACKUP_SCHEDULE` | Cadence: `off` / `daily` / `weekly` / `monthly`. |
| `BACKUP_TIME` | Time of day for the schedule (`HH:MM`), in the container's time zone (`TZ`, else UTC). |
| `BACKUP_RETENTION` | How many recent backups to keep before rotating out. |
| `BACKUP_UPLOAD_MAX_MB` | Max size of an uploaded backup ZIP for restore-from-upload. Default `512`. |

## What is NOT NutriTrace-specific

For reference, these are the shared cross-Trace-app env vars covered on the [Environment reference](../self-hosting/env-vars.md) page and not repeated here: `DB_PATH`, `UPLOADS_PATH`, `PORT`, `BASE_URL`, `PUBLIC_URL` (also the app's own address when, from the next release, the server refuses changes sent from other sites' pages; see [If changes are refused](../getting-started/reverse-proxy.md#cross-site-refused)), `LOG_LEVEL`, `NODE_ENV`, `JWT_SECRET`, `TOKEN_ENC_KEY`, `RECOVERY_TOKEN`, `INSECURE_COOKIES`, `FRAME_ANCESTORS`, `MAX_SESSION_HOURS`, `SMTP_*`, `OIDC_*`.

## Related

- [Environment reference (shared)](../self-hosting/env-vars.md)
- [Settings reference](settings.md)
- [Open Food Facts](off.md)
- [Wellness and wearables](wellness.md)
