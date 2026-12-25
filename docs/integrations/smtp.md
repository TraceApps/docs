# Email / SMTP

SMTP is optional. The app runs fine without it. Turn it on if you want any of these:

- **Password resets** (the `Forgot password?` link on the login screen). Every app.
- **User invites** (the admin invites someone by email instead of handing them a link). Every app.
- **Weekly summary emails** (opt-in per user). CookTrace, LiftTrace, and NutriTrace.
- **Share / feedback notifications** when someone reaches out to you: recipe-shared (CookTrace), food-shared and meal-shared (NutriTrace), coach-feedback (LiftTrace, gated on the same `notifCoachFeedback` opt-in as the push notification).

Without SMTP, password resets and invites fall back to admin-generated links, and the summary/share emails silently skip. Push notifications (expiration digests, cook-day reminders, rest-timer, water reminders, and so on) are delivered by the [notifications channel](notifications.md), not SMTP.

## Where the settings live

All four apps expose SMTP at `Settings → Email` as its own section, with the same fields. All four call the same `POST /api/app-config` (per-field save) and `POST /api/app-config/test-email` (test send) endpoints server-side.

## Field-by-field

| Field         | `app_config` key | Notes                                                                                     |
| ------------- | ---------------- | ----------------------------------------------------------------------------------------- |
| SMTP Host     | `smtp_host`      | e.g. `smtp.fastmail.com`, `smtp.gmail.com`, `smtp.postmarkapp.com`.                       |
| Port          | `smtp_port`      | Defaults to `587`. Use `465` for implicit TLS, `2525` if your provider offers it.         |
| TLS           | `smtp_secure`    | Boolean toggle. Turn on for port 465 (implicit TLS). Off for 587 (STARTTLS is auto).      |
| Username      | `smtp_user`      | Usually the mailbox address. Provider-specific for API-backed transports (see below).      |
| Password      | `smtp_pass`      | See "The Change button" below.                                                            |
| From address  | `smtp_from`      | Can be a bare address (`noreply@example.com`) or `Name <addr@example.com>` display form.  |

### The Change button (password field)

The password field never round-trips a real value to the browser. The server redacts stored passwords on GET and returns `••••••••` as a placeholder. When the form sees that placeholder, it locks the input read-only and swaps the reveal button for a **Change** button. Tap Change to blank the field, then type a new password. If you Save without touching the password field (still showing `••••••••`), the stored password is left alone.

This is the same reason the "reveal password" eye icon disappears once a password is stored: there is nothing meaningful to reveal, because the app doesn't have the plaintext to show you.

## Send Test

The Send Test button opens a small dialog that asks where to send the test. It defaults to your account's own email address, but you can type anything.

The test is a real, branded HTML email (same wrapper as the password reset and invite templates), not a bare SMTP handshake. If it arrives in the recipient's inbox, the whole delivery pipeline works, styling included. If you get a green banner but no email, check the recipient's spam folder before assuming SMTP is broken.

The dialog runs against the currently-typed form values, not the last-saved ones. So you can try `smtp.example.com` and hit Test without saving; if it fails, the save is safe to skip.

## Env-lock

Set `SMTP_HOST` in the environment (or via `SMTP_HOST_FILE`), along with whichever of `SMTP_PORT / SMTP_SECURE / SMTP_USER / SMTP_PASS / SMTP_FROM` you need, and the Settings form freezes with a lock banner. All fields become read-only until `SMTP_HOST` is removed and the server is restarted; the values it used stay in the form to edit. The other variables without `SMTP_HOST` don't lock the form, and an empty variable never replaces a saved value. Before NoteTrace 1.2.0 and the other apps' next releases, NutriTrace, CookTrace and NoteTrace locked on any of the variables and stayed locked after they were removed ([nutritrace#324](https://github.com/TraceApps/nutritrace/pull/324)).

```env
SMTP_HOST=smtp.fastmail.com
SMTP_PORT=587
SMTP_USER=you@example.com
SMTP_PASS_FILE=/run/secrets/smtp_pass
SMTP_FROM=CookTrace <noreply@example.com>
```

Env vars take priority over anything already in `app_config`, and the seed runs on every boot.

## Provider quirks

**Gmail.** SMTP requires an [App Password](https://support.google.com/accounts/answer/185833), not your Google account password. Enable 2FA on the account first, then generate an App Password and use that as `SMTP_PASS`. Host `smtp.gmail.com`, port `587`, TLS off (STARTTLS auto).

**Postmark.** Use your Server API token as *both* `SMTP_USER` and `SMTP_PASS`. Host `smtp.postmarkapp.com`, port `587`. The From address must be a verified sender in the Postmark dashboard.

**Mailgun.** Use SMTP credentials (found under `Sending → Domain Settings → SMTP Credentials`), not your Mailgun API key. Host `smtp.mailgun.org` or `smtp.eu.mailgun.org`, port `587`.

**AWS SES.** Generate SMTP credentials from the SES console (they're different from your AWS access keys). Host `email-smtp.<region>.amazonaws.com`, port `587`.

**Local test relay.** [MailHog](https://github.com/mailhog/MailHog) or [Mailpit](https://github.com/axllent/mailpit) at `smtp.local:1025` (no TLS, no auth) is the easy way to inspect templates without sending real mail.

## Links in emails

Password reset, invite and sharing emails link back to the app.

- **NutriTrace 1.4.0, NoteTrace 1.1.0 and LiftTrace 1.4.0 and later, and CookTrace from its next release**: the address comes from `PUBLIC_URL` when it's set, and otherwise from an address an admin has opened the app at, never from the request that asked for the email (anyone can fake that one to point a reset link at their own site). Set `PUBLIC_URL` to the full address people use, for example `https://nutrition.example.com`, or `https://example.com/nutritrace` behind a subpath. Until it's set or an admin has opened the app once, password reset and sharing emails aren't sent; the server log says why. LiftTrace uses the same address in its invite, coaching and weekly summary emails, and CookTrace in its invite, recipe sharing and weekly summary emails. Links keep a `BASE_URL` subpath.
- **CookTrace before its next release** builds the link from the address the request came in on (`X-Forwarded-Host` behind a reverse proxy, otherwise `Host`), so make sure your proxy passes the public host name. It also reads `PUBLIC_URL` for the links in its weekly summary email. LiftTrace before 1.4.0 built its links the same way, without `PUBLIC_URL`.

## Troubleshooting

If Send Test returns "SMTP test failed":

- Check host + port + TLS combo. Port 465 needs TLS on; 587 wants TLS off (STARTTLS is auto-negotiated).
- Confirm the account isn't locked / rate-limited by the provider (Gmail is particularly stingy).
- Check `docker compose logs` for the underlying nodemailer error; the UI shows only the short form.

## Related

- [Push notifications](notifications.md)
