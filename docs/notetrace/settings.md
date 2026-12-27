# Settings reference

Every section on the NoteTrace Settings page, and where to read more. Per-user sections apply to the signed-in account. Admin sections apply to the whole server and only appear for the `admin` role. Use the search box at the top of Settings to jump to a section by name or keyword (search for "keep", "lock", "shopping", "shortcuts", "density", or "ntfy", for example).

Settings is grouped into **Display**, **Integrations**, **App**, and **Admin**. On a wide screen the sections sit in a rail on the left; on a phone each opens as its own page.

## Profile (per-user)

Top of the page: avatar, name, and role. Opens the profile page for display name, password, biometric sign-in (Android), and sign out.

### Two-Step Sign-In

In Settings > Profile, for accounts that sign in with a password (from 1.2.0). **Set Up Two-Step Sign-In** asks for your password, shows a QR code and key for an authenticator app, turns on after a right code, and shows ten recovery codes once. When on: **New Recovery Codes** and **Turn Off** (each needs your password and a code). Single sign-on accounts are told their provider handles it. Kept on the server, not on the device. See [Two-step sign-in](../auth/two-step.md). Linking a sign-in provider under Linked Accounts asks for your password, and the code, first, and a changed email waits for the same check (**Confirm Your New Email**); see [Linking a provider yourself](../auth/oidc.md#linking).

### Sign Out Everywhere

In Settings > Profile, under Security. **Sign Out Everywhere** (from 1.2.0) signs your account out on every other browser, phone and watch after asking; this one stays signed in. Changing your password does the same. API tokens keep working. See [Signing other devices out](../auth/sessions.md#sign-out-everywhere).

## Display

### Appearance (per-user)

- **Theme**: System Default, Dark, or Light.
- **Accent Color**: preset accents, Lavender by default.
- **Navigation Style**: **Auto** (the default) fits the screen: tab bar and ☰ menu on a phone, icons beside the page on an unfolded foldable or small tablet, the full sidebar on a larger screen. Or pick Bottom Tab Bar, Side Panel, or Both.
- **Persistent Sidebar**: on wider screens the sidebar stays open (on by default; from 600px with Auto, 768px otherwise). With Auto, an unfolded foldable or small tablet remembers its own choice of icons or the full sidebar. With Navigation Style set to Both, the tab bar sits beside it. Collapse it to icons with the button beside the logo.
- **Start Page**: open NoteTrace to Notes (the default), Tasks, Reminders, or Archive.
- **Reduce Motion**, **Page Banners**, and **Animation Style**, shared with the other Trace apps.

The pinned sidebar collapses to icons with the button beside the logo, and the ☰ at the top of the icons opens it again.

### Notes

How notes behave, rather than how the app looks.

- **Card Density**: Comfortable or Compact. Per device.
- **Show Every Checklist in Tasks**: Tasks lists every open item from every checklist, not just dated items and checklists set to Show in Tasks. Off by default; synced to your account.
- **Note Order**: Last Edited or Your Order (the order you drag notes into). Synced to your account.
- **Label Order**: A to Z, Most Used, or Custom (the order you drag labels into in Edit Labels). Synced to your account. See [Notes, checklists and labels](notes.md).
- **On Your Watch**: which notes and checklists the [Wear OS app](wear.md) shows. Everything by default; pick individually when the list gets long. Synced to your account.
- **Swipe to Archive** (touch screens): swipe a card sideways to archive it, with Undo. Per device.
- **Keyboard Shortcuts** (devices with a keyboard): single-key shortcuts on or off, and **View** to see them all. Per device. See [Keyboard shortcuts](shortcuts.md).
- **Link Previews**: show the first link's title, image, and site on cards. Synced to your account.
- **Templates**: the notes you saved to start from, with Rename and Delete (with Undo). Synced to your account. See [Templates](features.md#templates).

### Regional (per-user)

- **Language**: the app's language. The picker lists the languages translated so far; anything not yet translated shows in English. To add or improve a language, see [Translations](../contribute/translations.md).
- **Date Format**: `YYYY-MM-DD`, `MM/DD/YYYY`, `DD/MM/YYYY`, or natural.
- **Time Format**: 12-hour or 24-hour. Also used by reminder times.

Until you pick them (from 1.2.0), these start from the server's [defaults for everyone](#defaults-for-everyone) when an admin set any, and otherwise from your browser's or phone's region: a British browser starts with day-first dates and the 24-hour clock. Opening this page saves nothing: only what you change is yours, and stays when the defaults change.

## Integrations

### Trace AI (per-user)

Provider, key, and model for the Trace assistant. See [Setting up Trace](../trace/setup.md).

- **Transcribe Voice Notes**: Trace writes out new voice notes (on by default). Needs OpenAI, Gemini, or an OpenAI-compatible Whisper server.
- **Summarize Long Recordings**: a recording over 10 minutes also gets a short summary when it is transcribed (off by default). Shorter recordings have a **Summarize** button on them instead. See [Voice notes](voice-notes.md#summaries).
- **Transcription Model**: overrides the default speech-to-text model name. Empty uses the default. With OpenAI, `whisper-1` gives transcripts with timestamps until OpenAI shuts it down on February 26, 2027. See [Voice notes](voice-notes.md#transcripts).
- **Read Text in New Images**: Trace reads the text in every image you add (off by default; sends each image to your provider).

See [Trace in NoteTrace](trace.md).

### CookTrace (per-user)

Link a CookTrace server with its address and an API token with the **shopping** scope, or unlink it. Linked, **Shopping** appears in the menu. Needs a NoteTrace server, so it's unavailable in Android local mode. See [CookTrace shopping list](cooktrace.md).

### API Tokens (per-user)

Your own personal access tokens (prefix `note_pat_`) for scripts, other apps, and the MCP endpoint, on a server with user accounts. Each account sees and revokes only its own tokens. Admins can give a token the MCP scopes; see [Model Context Protocol (MCP)](mcp.md). From 1.2.0, any account can make a **notes:create** token, which lets another app add notes and tasks to that account through the [public REST API](public-api.md), and nothing else; until then, API Tokens is under Admin and only for admins. Creating a token asks for your password, and your two-step code when that's on (an account that only signs in through single sign-on: a sign-in in the last 15 minutes), and when it should expire: in 30 days, 90 days (the default), 1 year, or No Expiry. From 1.2.0; see [API tokens](../auth/sessions.md#api-tokens).

## App

### Server Connection (Android)

Switch between local mode and a server, and see sync status. To connect, type the server's address: its SSO buttons appear, along with username and password when the server allows them. SSO here needs a NoteTrace 1.1.0 or later server. If the app can't load the server's sign-in options it says so, with **Retry**. See [Local vs server-connected mode](../mobile/modes.md) and, behind a sign-in proxy, [The Android app behind a sign-in proxy](../getting-started/reverse-proxy.md#android-behind-a-login).

### App Lock (Android, per-device)

**Lock NoteTrace** and **Lock After**. See [App Lock](android.md#app-lock).

### Notifications (per-user)

- **Enable on This Device**: reminder notifications on this phone, or in this browser while NoteTrace is open. Set per device.
- **Browser Permission** (web): asks the browser once to allow notifications.
- **Exact Reminder Times** (Android): appears only when the phone isn't letting NoteTrace fire at the exact minute, with an **Allow** button.
- **Push Service**: None, Apprise, Gotify, or ntfy, with a **Send Test** button. See [Push notifications overview](../integrations/notifications.md).
- **Note Reminders**: when on (the default), the server sends due reminders through the push service. See [Reminders](reminders.md#from-the-server).
- **Tasks Due** and **Time**: one notification a day listing checklist items due today and overdue. Off by default; syncs across devices. See [Due dates and Tasks](notes.md#due).

### Import & Export (per-user)

Google Keep, Evernote, Memos, Blinko, and Markdown import, and Markdown export. See [Import and export](import-export.md).

### Backup

Full backups, scheduled auto-backups (admin), restore from a zip, and the [portable JSON export](import-export.md#portable-json). On Android local mode, a local backup zip. See [Backups and restore](../self-hosting/backups.md).

A full backup holds everything the server keeps: accounts and their settings, notes with their checklist items, labels, attachments, version history and sharing, Trace chats, OIDC providers and links, pending invitations, API tokens, webhooks, and the uploads folder (images, voice notes, drawings, and files). Left out on purpose: sign-ins in progress, password reset tokens, the notification log, and the link preview cache, all of which are short-lived or refill themselves.

The Android local backup (local mode) holds the same note data from the device: notes, checklist items, labels, attachments, version history, settings, and Trace chats, plus the files themselves. API keys, passwords and tokens are left out, and sync bookkeeping stays on the device. See [On a phone without a server](../self-hosting/backups.md#on-a-phone-without-a-server).

**Clear All Data** deletes your notes, labels and Trace chat, and keeps settings and credentials. **Clear All Settings** resets preferences, credentials and API keys, and keeps your notes.

### Updates

Stable or Dev channel and the in-app updater. See [Release channels](../reference/release-channels.md).

### Diagnostics

Server and sync status, for troubleshooting.

## Admin

### Users

Invite people, change roles, reset passwords, and remove accounts. **Reset Two-Step Sign-In** for someone who has it on (your own password needed), and **Require Two-Step Sign-In for Everyone**, which takes everyone who signs in with a password through setup at their next sign-in (see [Two-step sign-in](../auth/two-step.md#require-it-for-everyone)). Accounts are also who you can [share notes](sharing.md) with. See [Local users, invites, roles](../auth/local-users.md).

#### Defaults for Everyone

From 1.2.0. What anyone who hasn't chosen their own starts with: **Language**, **Date Format** and **Time Format**. **Each Device** (the default) leaves it to each browser's or phone's region. A person's own choice in Regional always wins, and nothing is written into their settings, so changing a default here reaches everyone who still hasn't chosen. A default set by a `DEFAULT_*` [environment variable](env-vars.md#defaults-for-everyone) shows here, locked.

### Authentication

Password policy, session length, and OIDC providers. See [OIDC / SSO overview](../auth/oidc.md).

### Webhooks

Signed outgoing webhooks for `note.created`, `checklist.completed`, and `reminder.fired`. Needs `WEBHOOKS_ENABLED=1`. See [Webhooks](webhooks.md).

### Email

SMTP for password resets and invites. See [Email / SMTP](../integrations/smtp.md).

## Support

Ways to support NoteTrace, which is free and never unlocks anything for support: sponsoring, **Star on GitHub**, **Report a Bug**, and **Help Translate**, which opens NoteTrace on [Weblate](https://hosted.weblate.org/projects/notetrace/) (see [Translations](../contribute/translations.md)).

## About

Version, links, and licenses.
