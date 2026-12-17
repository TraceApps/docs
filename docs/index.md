---
hide:
  - navigation
  - toc
---

# TraceApps

<p style="font-size:1.25rem; margin-top:-0.5rem;">Four self-hosted apps. One design language. Your data on your hardware.</p>

TraceApps is a family of four single-container self-hosted apps. They share the same install story, the same on-device AI assistant ("Trace"), the same data-stays-on-your-hardware principles, and the same Android companion model. Pick the app you want. The shared setup pages here (Docker install, OIDC, Trace AI, backups, mobile) are written once and apply to all four.

<div class="grid cards" markdown>

-   ![CookTrace](assets/img/cooktrace-logo.png){ width="120" .app-card-icon }

    **CookTrace**

    Recipes, pantry, cook mode. Meal plan and grocery-list your week.

    [:octicons-arrow-right-24: CookTrace docs](cooktrace/index.md)

-   ![LiftTrace](assets/img/lifttrace-logo.png){ width="120" .app-card-icon }

    **LiftTrace**

    Track every rep, set, and PR. Programs, progressions, coaching.

    [:octicons-arrow-right-24: LiftTrace docs](lifttrace/index.md)

-   ![NoteTrace](assets/img/notetrace-logo.png){ width="120" .app-card-icon }

    **NoteTrace**

    Notes, checklists, and reminders. A self-hosted Google Keep.

    [:octicons-arrow-right-24: NoteTrace docs](notetrace/index.md)

-   ![NutriTrace](assets/img/nutritrace-logo.png){ width="120" .app-card-icon }

    **NutriTrace**

    Food diary, adaptive calorie goals, wearable-informed wellness.

    [:octicons-arrow-right-24: NutriTrace docs](nutritrace/index.md)

</div>

## From TraceApps

The same principles, a different job. These apps aren't built on the Trace stack, so the shared setup pages here don't apply to them, and each has its own docs. [What sets them apart](from-traceapps/index.md).

<div class="grid cards from-traceapps" markdown>

-   ![Fathom](assets/img/fathom-logo.png){ width="120" .app-card-icon }

    **Fathom**

    An all-in-one Jellyfin client for desktop and Android, with Seerr requests and YouTube built in.

    [:octicons-arrow-right-24: Fathom docs](https://traceapps.github.io/fathom/)

-   ![Periscope](assets/img/periscope-logo.png){ width="120" .app-card-icon }

    **Periscope**

    Every computer you look after, from anywhere: remote desktops, terminals and files, with your own remote access platform. In preview.

    [:octicons-arrow-right-24: Periscope docs](https://traceapps.github.io/periscope/)

</div>

## New here?

Start with **[Get Started → Install with Docker Compose](getting-started/compose.md)**. One page covers every app with per-app tabs.

If you already have one Trace app running and want to add another, jump to **[How the apps compare](self-hosting/compare.md)** for the volume, port, and base-image differences.

## Shared plumbing

Written once, applies to every app:

- **[Trace AI](trace/setup.md)** covers Claude, OpenAI, Gemini, and local models. Same setup surface across apps.
- **[Authentication](auth/oidc.md)** covers local users plus full OIDC/SSO recipes for Authentik, Keycloak, Pocket-ID, Authelia, Google, and Auth0.
- **[Backups and restore](self-hosting/backups.md)** covers three layers: volume copy, in-app full-backup ZIP, and portable JSON export.
- **[Mobile app](mobile/install.md)** covers install, keystore, sync model, and the server-connected vs local mode picker.
- **[Environment reference](self-hosting/env-vars.md)** lists the env vars the apps share in one comparison table.

## Principles

- **Self-hosting is free and always will be.** Server, PWA, and source never paywalled.
- **No telemetry.** None of the apps phone home.
- **Your data, your hardware.** SQLite files plus an uploads folder. Back up with `cp`, restore with `cp`.
- **[AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html).** The network-use clause keeps it that way.

---

<small>Source: [github.com/TraceApps/docs](https://github.com/TraceApps/docs) · Apps: [CookTrace](https://github.com/TraceApps/cooktrace) · [LiftTrace](https://github.com/TraceApps/lifttrace) · [NutriTrace](https://github.com/TraceApps/nutritrace)</small>
