# ADR 0005: The Oculus remote is the only default Flatpak remote

- Status: Accepted

## Context
The image used to add Flathub and elementary's remote. Software (from AppCenter) lists apps from every enabled remote, so what a fresh install shows depends on which remotes ship. elementary's apps and the browser should come from a source we control and build against our own runtime, and third-party stores should stay a user choice.

## Decision
- The only preinstalled remote is **Oculus Apps** (`oci+https://flatpakrepo.oculusdesktop.com`, defined in `/etc/flatpak/remotes.d/oculus.flatpakrepo`). It is built daily from `oculus-desktop/flatpak-remote` against `com.oculusdesktop.Platform` and published as OCI images on ghcr.io.
- Fedora Flatpaks, Flathub and FlatPark are shipped only as definitions in `/usr/share/oculus/remotes/`. They are added when the user switches them on, in Software or on the Onboarding "Get More Software" page, which also offers the opt-in Extra Codecs app (`flatpak-remote/extra-codecs`). FlatPark's definition pins the repository GPG key.
- The default apps (`/usr/share/oculus/preinstall.list`: the elementary first-party apps and Epiphany) are not part of the image. `oculus-flatpak-preinstall` downloads them on first boot, and Initial Setup shows the progress before it finishes. When the download fails, setup can be finished anyway and the service keeps retrying. A marker per app in `/var/lib/oculus/preinstall/` means an app the user removes is not put back. Once a language has been chosen, `oculus-flatpak-languages` fetches the apps' translations for it.
- Until December 2026 the apps were baked into the image as a seed installation and copied to `/var/lib/flatpak` on first boot, so they worked without a network. That was dropped to save disk space: the image carried about 3.5 GiB of apps that could not be removed and went stale once updated, next to the copy in `/var`.
- The apps in `/usr/share/oculus/protected-apps.list` (the browser) are protected in Software: it doesn't offer to uninstall them.
- Epiphany is no longer an RPM. Apps that stay RPMs are listed in `/usr/share/oculus/filters/in-image-apps.filter`, generated at image build time, for use as a filter on the optional remotes.

- **Sideload** (`oculus-sideload`) stays in the image. It only adds a remote when the user opens a `.flatpakref` file themselves, which is an explicit action, so it does not conflict with third-party remotes being opt-in. Its installs go to the Flatpak installations (`/var`, `~`), not `/usr`.

## Consequences
- The first boot needs network access to finish installing the default apps and the browser. There is no offline fallback: the installer already needs a network to fetch the OS image.
- Epiphany's dconf defaults in `00-oculus-defaults` no longer apply to the Flatpak. They must move into the app.
- Remote switching in Software and per-origin curation are changes to Software, tracked separately.
