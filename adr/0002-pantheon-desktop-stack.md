# ADR 0002: Pantheon from our own repositories and COPR, with dconf layering

> Since this decision, the components that originated at elementary OS have been heavily modified and are now maintained by Oculus.

- Status: Accepted (amended 2026-12-03; the original draft assumed Fedora packages)

## Context
We want the elementary OS Pantheon desktop without diverging far from it. Checking Fedora 45 showed it ships only `granite` (an old 6.x) and `elementary-icon-theme`. There is no `gala`, `wingpanel`, `switchboard`, `dock`, `greeter`, Files or Terminal.

## Decision
- Bring the required elementary repos into the org as `oculus-desktop/oculus-<name>` (the prefix avoids clashes with our own `installer`, `docs` and `.github`).
- Package them as RPMs from `oculus-desktop/packages`, build them in GitHub Actions for Fedora 45, publish the resulting dnf repository to GHCR (GitHub Packages) as the OCI image `ghcr.io/oculus-desktop/pantheon-repo`, and have `os-image` mount that image at build time.
- Customize only through configuration layers: the system dconf database, systemd presets, and small RPMs.
- Keep our repositories as close to upstream as possible. Tag upstream releases. When the release does not build on Fedora 45, tag a known upstream `main` commit (`<version>-oculus.N`). Carry downstream patches on `oculus/*` branches, each with a removal condition (for example, upstream gaining the feature itself).
- **No upstream contributions for elementary code.** elementary does not accept AI-assisted contributions, and our patches are AI-assisted. Patches therefore stay downstream in our repositories. We must not submit them upstream, and we pick up upstream fixes by rebasing, not the other way around.

- **Every default Pantheon component comes from an `oculus-*` repository**, tracking upstream `main` (elementary 9). The required set is `os-image/rootfs/usr/share/oculus/required-packages.txt`; the image build fails if one is missing or if an upstream `pantheon-*`, `elementary-*`, `switchboard*`, `wingpanel*` or `gala` package gets installed. Intentional Fedora exceptions: `gnome-session`, `gnome-settings-daemon` (required by `oculus-session-settings`) and `xdg-desktop-portal-gtk` (generic GNOME upstream, not an elementary component).
- Switchboard plugs and apps are added to that list as soon as they ship in elementary 9: notifications, online accounts (with Fedora `gnome-online-accounts` for OAuth providers), printers (cups), sharing (rygel), wacom, and Sideload, and System Monitor.

## Consequences
- Every downstream patch is ours to maintain indefinitely, which is a further reason to keep the patch count small and prefer upstream `main` snapshots.
- We own build, security-update and rebase work for about 40 components, and Fedora will not do it for us.
- Mutter moves fast. Fedora 45 has mutter 51, and several elementary releases only support mutter 50, so some components build from `main` or need patches (see `packages/COMPONENTS.md`).
- GitHub Packages has no RPM registry, hence the OCI wrapper. The repo was unsigned at first (`gpgcheck=0`); ADR 0034 signs the RPMs and makes the image build verify them. The repo is build-time only and not present in the final image. The `pantheon-repo` package must be public.
