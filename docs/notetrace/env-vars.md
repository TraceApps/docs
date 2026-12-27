# Env vars (NoteTrace-specific)

NoteTrace reads the same shared variables as the other Trace apps (`PORT`, `BASE_URL`, `JWT_SECRET`, `DB_PATH`, `UPLOADS_PATH`, `SMTP_*`, `OIDC_*`, `AI_*`, `INSECURE_COOKIES`, `FRAME_ANCESTORS`, `TZ`, `LOG_LEVEL`, `RECOVERY_TOKEN`, `TWO_STEP_KEY` (from 1.2.0), `TOKEN_ENC_KEY`, `<NAME>_FILE` secrets, and the rest). Those live on the shared [environment reference](../self-hosting/env-vars.md). This page lists the values that are specific to NoteTrace or worth calling out for it.

## Container

| Env var | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3004` | Port the server listens on inside the container. The sample compose file maps it to the same host port. |
| `DB_PATH` | `/data/db/notetrace.db` | SQLite database file. Mount `/data/db` as a volume. |
| `UPLOADS_PATH` | `/data/uploads` | Uploaded images, voice notes, files, and server-side backups. Mount `/data/uploads` as a volume. |
| `UPLOAD_MAX_MB` | `100` | The largest single upload (an image, a recording, or a file on a note), in MB. A bigger file is refused with a message saying so. Raise your reverse proxy's body limit to match (Nginx `client_max_body_size`). |
| `BASE_URL` | (empty) | Subpath mount, for example `/notetrace`. |
| `PUBLIC_URL` | (empty) | The full address people open the app at, subpath included (e.g. `https://notes.example.com`). Links in emails (password reset, invites, sharing) use it. Unset, they use an address an admin has opened the app at. From 1.2.0, it's also taken as the app's own address when it refuses changes sent from other sites' pages: set it when your reverse proxy passes neither the public `Host` nor `X-Forwarded-Host` (see [If changes are refused](../getting-started/reverse-proxy.md#cross-site-refused)). |
| `UPDATE_CHECK` | (unset) | `off` (or `0`, `false`, `no`) stops the server asking GitHub about new releases for good, whatever **Settings, Updates** says, and locks that setting. Unset, the setting decides. |

## Integrations

| Env var | Default | Purpose |
| --- | --- | --- |
| `WEBHOOKS_ENABLED` | (unset) | Set to `1` to turn on outgoing [webhooks](webhooks.md) (`note.created`, `checklist.completed`, `reminder.fired`). |
| `ALLOW_PRIVATE_WEBHOOK_URLS` | (unset) | Set to `1` to allow webhook targets on private or loopback addresses, such as a Home Assistant container on the same Docker network. |
| `MCP_ENABLED` / `MCP_WRITE_ENABLED` / `MCP_DESTROY_ENABLED` | (unset) | Model Context Protocol endpoint and its write and destructive tiers. See [MCP](mcp.md). |
| `ALLOW_PRIVATE_LINK_PREVIEWS` | (unset) | Set to `1` to show [link previews](notes.md#link-previews) for links to LAN, loopback, or Docker network addresses. |

## Trace

| Env var | Default | Purpose |
| --- | --- | --- |
| `AI_TRANSCRIBE_MODEL` | provider default | Speech-to-text model for [voice notes](voice-notes.md#transcripts) when Trace is set by env vars: `gpt-transcribe` on OpenAI (`gpt-4o-mini-transcribe` before NoteTrace 1.3.0), `whisper-1` on an OpenAI-compatible server. Gemini uses `AI_MODEL`. Whisper-style models give timestamped transcripts. |

## Audio

The Docker image includes a small audio-only ffmpeg, used to convert voice recordings browsers can't play (Google Keep's 3GP and AMR) and to split long recordings for transcription. Running the server outside Docker, install ffmpeg or point these at it; without it those two features are off and everything else works.

| Env var | Default | Purpose |
| --- | --- | --- |
| `FFMPEG_PATH` | `ffmpeg` | ffmpeg binary. |
| `FFPROBE_PATH` | `ffprobe` | ffprobe binary, used to read a recording's length. |

## Backup

| Env var | Default | Purpose |
| --- | --- | --- |
| `BACKUP_UPLOAD_MAX_MB` | `512` | Upload size cap (MB) for restoring a full-backup zip. |
| `BACKUP_SCHEDULE` | (unset) | `off`, `daily`, `weekly`, or `monthly`. Locks the Settings field when set. |
| `BACKUP_TIME` | (unset) | Auto-backup time (`HH:MM`, container time zone). Locks the Settings field. |
| `BACKUP_RETENTION` | (unset) | How many auto-backups to keep. |

## Defaults for everyone

From 1.2.0. What anyone who hasn't chosen their own starts with; each one set is locked in Settings > Users > [Defaults for Everyone](settings.md#defaults-for-everyone). Without them, each device's region decides. Values match without regard to case. An unknown value is ignored, with a warning in the log.

| Env var | Values |
| --- | --- |
| `DEFAULT_LANGUAGE` | `en` |
| `DEFAULT_DATE_FORMAT` | `ISO` \| `US` \| `EU` \| `natural` |
| `DEFAULT_TIME_FORMAT` | `12h` \| `24h` |

## Path convenience (Docker Compose only)

| Env var | Default | Purpose |
| --- | --- | --- |
| `DATA_DB_PATH` | (compose) | Host folder for the database volume. Read by the compose file, not by the app. |
| `DATA_UPLOADS_PATH` | (compose) | Host folder for the uploads volume. |

## No env vars needed

Reminders, sharing, and imports have no server settings. Server reminder delivery runs whenever a user has a push service or a `reminder.fired` webhook set up. Imports are sent in batches of up to 500 notes, so they fit within the server's normal request limits without tuning.

## Related

- [Install with Docker Compose](../getting-started/compose.md)
- [Docker Secrets (*_FILE)](../self-hosting/secrets.md)
