# ADR 0002: Pantheon from our own forks and COPR, with dconf layering

- Status: Accepted (amended 2026-12-03; the original draft assumed Fedora packages)

## Context
We want the elementary OS Pantheon desktop without maintaining a deep fork. Checking Fedora 45 showed it ships only `granite` (an old 6.x) and `elementary-icon-theme`. There is no `gala`, `wingpanel`, `switchboard`, `dock`, `greeter`, Files or Terminal.

## Decision
- Fork the required elementary repos into the org as `oculus-desktop/oculus-<name>` (the prefix avoids clashes with our own `installer`, `docs` and `.github`).
- Package them as RPMs from `oculus-desktop/packages`, build them in COPR for Fedora 45, and install them in `os-image` from that COPR.
- Customize only through configuration layers: the system dconf database, systemd presets, and small RPMs.
- Keep forks as close to upstream as possible. Tag upstream releases. When the release does not build on Fedora 45, tag a known upstream `main` commit (`<version>-oculus.N`). Carry downstream patches on `oculus/*` branches, each with a removal condition, and send them upstream.

## Consequences
- We own build, security-update and rebase work for about 40 components, and Fedora will not do it for us.
- Mutter moves fast. Fedora 45 has mutter 51, and several elementary releases only support mutter 50, so some components build from `main` or need patches (see `packages/COMPONENTS.md`).
- The base image depends on a COPR repo. Production images should mirror or sign it.
