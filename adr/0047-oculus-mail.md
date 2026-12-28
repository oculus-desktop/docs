# ADR 0047: Oculus Mail, from elementary Mail

## Status
Accepted (2026-12-25).

## Context
`com.oculusdesktop.mail` was built from upstream `elementary/mail`, with the Ask work applied as patches at build time.
The patches had grown into a feature of their own, and upstream is on GTK 3 and Granite 6.

## Decision
- **Our own repository, `oculus-desktop/oculus-mail`,** with elementary's history and an `upstream` remote. Upstream changes are
  merged by hand. The port rewrites most UI files, so later merges will conflict there.
- **GTK 4, Granite 9 and WebKitGTK 6.0,** with libadwaita only where Granite has nothing (ADR 0040's rule). Widgets
  that apps share and Granite lacks are in Marble. The version follows the Platform (27.0).
- **The app ID stays `com.oculusdesktop.mail`,** so accounts and data carry over. It replaces `io.elementary.mail`,
  which had been dropped from the remote without a way across (`apps/superseded.yml`).
- **Saved mail first.** Stores are created offline, so the saved folder list and mail are shown before any server
  answers, and connecting happens in the background. Inbox, Sent and Drafts are kept on the computer.
- **Microsoft accounts** use evolution-ews, bundled in the Flatpak, with sign-in from Online Accounts.

## Consequences
- A green push to `oculus-mail` main rebuilds the Flatpak (`release-pipeline.md`).
- Camel drops messages of folders other than Inbox, Sent and Drafts a week after they were last opened.
