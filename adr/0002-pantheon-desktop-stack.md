# ADR 0002: Use upstream Fedora Pantheon packages with dconf layering

- Status: Accepted

## Context
We want the elementary OS Pantheon desktop experience without maintaining a fork of it.

## Decision
Install Pantheon from Fedora's own packages (`pantheon-session-settings`, `gala`, `wingpanel`, `switchboard`, `elementary-files`, `elementary-terminal`, and the icon and GTK themes). Customize only through configuration layers: the system dconf database (`/etc/dconf/db/local.d`), systemd presets and small RPMs from `packages`.

## Rationale
- Fedora packaging already tracks upstream, receives security updates and is built in Fedora infrastructure.
- dconf layering keeps our defaults separate from vendor files, so upstream updates merge cleanly and users can override per-user.
- Avoids a long-lived patch stack. Patches that are truly needed live in `packages` and are upstreamed where possible.

## Consequences
- We depend on Fedora's Pantheon maintenance. Package names and availability must be verified per Fedora release.
- Some elementary OS first-party apps and polish may be missing or lag.
