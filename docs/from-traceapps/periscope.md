# Periscope

**Every computer you look after, from anywhere.** Remote desktops, terminals
and files in one app, and your own remote access platform to go with it.

!!! note "Preview"
    Periscope is in public preview (1.0.0-preview.1). Everything planned
    for this round is built, and it's being tested on real hardware now.
    Some of it has only run in test setups.
    [Tested On](https://traceapps.github.io/periscope/tested-on/) lists, for each platform
    and feature, what has been proven on real hardware and what only in
    test setups. If something doesn't work
    on yours, [report it](https://github.com/TraceApps/periscope/issues/new/choose).

Periscope is two things that work together:

- **An app** for Android, Linux and Windows that speaks the protocols your
  computers already have: RDP, VNC and SSH with an SFTP file browser, plus
  Wake-on-LAN. It's fully useful on its own.
- **A self-hosted platform:** Periscope Agent on each computer (Linux and
  Windows) streams its screen with the graphics card's own encoder, and
  Periscope Server (one Docker container) signs people in, adds computers
  with an install link, and connects them from anywhere, relaying only when
  the two ends can't reach each other. Every agent session is end-to-end
  encrypted, and any browser can be the viewer.

It's built to replace TeamViewer, AnyDesk, RustDesk and Chrome Remote Desktop for the
computers you look after, and Microsoft Remote Desktop, Remmina and Termius as
the app you reach them with. Free for any use, work included, with no limit
on computers, people or sessions.

## How it differs from the Trace apps

- **Its own install.** The server is `ghcr.io/traceapps/periscope-server` (tags
  `1.0.0-preview.1` and `dev`; there is no `latest`), on
  port 28740 (TCP for the web page, UDP for the relay), with its own
  `PERISCOPE_*` settings. The Trace apps' Docker, environment and backup
  pages don't apply.
- **Its own sign-in.** Accounts, two-step verification and single sign-on
  are built into Periscope Server, configured the same way in spirit
  (Authentik, Authelia, Keycloak, Pocket ID, Google) but on its own pages.
- **No Trace AI, no sync with the Trace apps.** It doesn't share data with
  them.

## Documentation

- [Periscope documentation](https://traceapps.github.io/periscope/): install,
  the app, the agent, the server, the browser viewer, troubleshooting.
- [Source and releases](https://github.com/TraceApps/periscope).
