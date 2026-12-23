# Dev setup

The four apps share a stack, so this page covers all of them. Where the setup diverges (backend port, native scraper, DuckDB, ffmpeg), it is called out per app.

## Prerequisites

- **Node 24** (the Docker base image is `node:24-alpine` for LiftTrace and NoteTrace, `node:24-slim` for CookTrace and NutriTrace). Node 20 is past end of life and other majors are not tested. nvm is the easy path:

    ```bash
    nvm install 24
    nvm use 24
    ```

- **Git**, plus a GitHub account if you plan to open a PR.
- **Python 3, make and a C++ compiler** (`build-essential` on Debian and Ubuntu, Xcode Command Line Tools on macOS, Visual Studio Build Tools on Windows) for every app: `npm install` in `server/` runs node-gyp for better-sqlite3. CookTrace also uses Python 3 for its recipe-scrapers tier outside Docker.
- **JDK 17 + Android Studio** only if you plan to build the Android app. Not needed for backend or PWA work.

## Clone the app you want to work on

Each app lives in its own repo under [TraceApps on GitHub](https://github.com/TraceApps). Clone the one you want, then check out the `dev` branch (everything goes to `dev` first; `main` is squash-merged release commits only).

=== "CookTrace"

    ```bash
    git clone https://github.com/TraceApps/cooktrace
    cd cooktrace
    git checkout dev
    npm install
    cd server && npm install && cd ..
    ```

=== "LiftTrace"

    ```bash
    git clone https://github.com/TraceApps/lifttrace
    cd lifttrace
    git checkout dev
    npm install
    cd server && npm install && cd ..
    ```

=== "NoteTrace"

    ```bash
    git clone https://github.com/TraceApps/notetrace
    cd notetrace
    git checkout dev
    npm install
    cd server && npm install && cd ..
    ```

=== "NutriTrace"

    ```bash
    git clone https://github.com/TraceApps/nutritrace
    cd nutritrace
    git checkout dev
    npm install
    cd server && npm install && cd ..
    ```

## Ports

| App | Vite dev server | Backend Express |
|-----|-----------------|-----------------|
| CookTrace  | `:5175` | `:3003` |
| LiftTrace  | `:5173` | `:3002` |
| NoteTrace  | `:5173` | `:3004` |
| NutriTrace | `:5173` | `:3001` |

Vite falls forward if a port is already taken (`:5174`, `:5175`), so if you run two apps side by side, check the terminal for the real URL.

## Two dev flows

Both flows work for all four apps. Pick based on what you are changing.

### Path A: Vite dev server with API proxy

Fast HMR, but the frontend runs on a separate origin (`:5173` or `:5175`) from the backend (`:3001`, `:3002`, `:3003` or `:3004`). Vite proxies `/api` and `/uploads` through to the backend. Handy for iterating on markup and Svelte components.

```bash
# terminal 1: backend
cd server && node index.js

# terminal 2: frontend
npm run dev
```

Open the Vite URL that the second terminal prints.

### Path B: Single-origin build

Build the frontend, drop it into `server/dist`, and let Express serve the built bundle. This matches exactly what the production Docker image does, so it is the reliable path when you want to verify a branch end to end.

```bash
npm run build
rm -rf server/dist && cp -r dist server/dist
cd server && node index.js
```

Open the backend port from the table above (`http://localhost:3001` for NutriTrace, `:3002` for LiftTrace, `:3003` for CookTrace, `:3004` for NoteTrace). Re-run all three lines after any frontend change; the server templates `dist/index.html` at startup, so a rebuild needs a server restart to be picked up. Backend-only changes just need the server restarted.

!!! tip "Blank page in Path A"
    A stale PWA service worker will keep serving the previous shell even though your new build is on disk. Open DevTools, unregister the service worker, clear site data, hard-reload. If that does not fix it, switch to Path B; single-origin sidesteps the whole class of problem.

## Per-app quirks

**CookTrace** has a Python tier for recipe scraping (`recipe-scrapers`, 300+ site-specific extractors). The Docker image bakes `python3` and the library in. Locally, set `PYTHON_BIN=python3` (or the full path to a venv) and install the library yourself: `pip install recipe-scrapers`. Without it, imports fall back to schema.org JSON-LD only.

**LiftTrace** builds pre-rendered rest-cue audio tones on first Android build via `npm run build:rest-tones`. It runs automatically as part of `npm run android`, `android:run`, and `android:debug`. If you only run `vite build`, the tones will be missing from the APK; use one of the `android:*` scripts instead.

**NoteTrace** uses ffmpeg to convert voice recordings imported from Google Keep (3GP/AMR) and to split long recordings for transcription. The Docker image builds a small audio-only ffmpeg in. Locally, install ffmpeg (with ffprobe) or point `FFMPEG_PATH` and `FFPROBE_PATH` at them. Without it, those two features are unavailable and everything else works.

**NutriTrace** and **CookTrace** use `node:24-slim` (Debian) rather than Alpine because DuckDB (the Open Food Facts / OFF local mirror) needs glibc. Local dev on Alpine or musl-libc distros will hit `Error loading shared library ld-linux-x86-64.so.2` when the OFF mirror layer tries to load. On glibc-based Linux, macOS, and Windows this is a non-issue.

## Android debug builds

Each app builds a debug APK at `android/app/build/outputs/apk/debug/app-debug.apk`:

| App | Command |
|---|---|
| CookTrace | `npm run android:apk:debug` |
| LiftTrace | `npm run android:debug` |
| NoteTrace | `npm run android:apk:debug` |
| NutriTrace | `npm run android:build`, then `cd android && ./gradlew assembleDebug` |

The debug APK is signed with the shared release keystore when `android/keystore.properties` is present (so it upgrades a release install in place), and with Android's own debug key otherwise.

Wireless ADB is the smoothest handset workflow. Enable **Developer options > Wireless debugging** on the phone, pair it once (the rotating port shows in the phone's Wireless debugging panel), then:

```bash
adb connect <phone-lan-ip>:<port>
adb -s <phone-lan-ip>:<port> install -r android/app/build/outputs/apk/debug/app-debug.apk
```

Debug and release builds apply the same rule to plain `http://`, from NutriTrace, LiftTrace and CookTrace 1.5.0 and NoteTrace 1.2.0: plain HTTP only to a server on your own network, after a warning ([LAN HTTP setup](../getting-started/lan-http.md#the-android-apps)). A server elsewhere needs HTTPS; see [HTTPS on the LAN](../self-hosting/lan-https.md).

## Commit and PR conventions

- **Target the `dev` branch, not `main`.** Every TraceApp uses the same workflow: work goes to `dev` first, gets exercised there (dev-latest APKs are cut from `dev`), and is bundled into `main` at release time via a squash-merge PR. PRs opened against `main` will be asked to retarget.
- Short one-line commit messages. Body only for architectural notes.
- Do not add `Fixes #NN` or `Closes #NN` trailers without asking; the maintainer prefers to close issues by hand after a release is out.
- No DCO, no CLA.
- If your change touches user-facing strings, add them to `src/i18n/en.json` in the same commit. See [Translations (i18n)](translations.md).
- If your change adds a Settings-panel field, add matching keywords to `SECTION_KEYWORDS` in `src/routes/Settings.svelte` so the in-Settings search finds it.

## Related

- [Translations (i18n)](translations.md)
- [Trace tool catalog](../reference/trace-tools.md)
- [Docker image tag matrix](../reference/image-tags.md)
