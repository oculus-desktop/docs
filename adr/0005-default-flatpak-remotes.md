# ADR 0005: The Oculus remote is the only default Flatpak remote

- Status: Accepted

## Context
The image used to add Flathub and elementary's remote. Software (the AppCenter fork) lists apps from every enabled remote, so what a fresh install shows depends on which remotes ship. elementary's apps and the browser should come from a source we control and build against our own runtime, and third-party stores should stay a user choice.

## Decision
- The only preinstalled remote is **Oculus Apps** (`oci+https://flatpakrepo.oculusdesktop.com`, defined in `/etc/flatpak/remotes.d/oculus.flatpakrepo`). It is built daily from `oculus-desktop/flatpak-remote` against `com.oculusdesktop.Platform` and published as OCI images on ghcr.io.
- Fedora Flatpaks, Flathub and FlatPark are shipped only as definitions in `/usr/share/oculus/remotes/`. They are added when the user switches them on, in Software or on the Onboarding "Get More Software" page, which also offers the opt-in Extra Codecs app (`flatpak-remote/extra-codecs`). FlatPark's definition pins the repository GPG key.
- The default apps (`/usr/share/oculus/preinstall.list`: the elementary first-party apps and Epiphany) are baked into the image at build time as a Flatpak seed installation in `/usr/lib/oculus/flatpak-seed`. `oculus-flatpak-seed` copies it into `/var/lib/flatpak` on first boot, offline, keeping the Oculus remote, so they are ordinary system Flatpaks that update from the remote. The seed is not registered as a Flatpak installation in the final image (its `oculus-seed.conf` is only used by the seed build stage), so `flatpak update` never tries to refresh it. `oculus-flatpak-preinstall` remains as a network fallback for list entries missing from the seed. A marker per app in `/var/lib/oculus/preinstall/` means an app the user removes is not put back.
- The apps in `/usr/share/oculus/protected-apps.list` (the browser) are protected in Software: it doesn't offer to uninstall them.
- Epiphany is no longer an RPM. Apps that stay RPMs are listed in `/usr/share/oculus/filters/in-image-apps.filter`, generated at image build time, for use as a filter on the optional remotes.

- **Sideload** (`oculus-sideload`) stays in the image. It only adds a remote when the user opens a `.flatpakref` file themselves, which is an explicit action, so it does not conflict with third-party remotes being opt-in. Its installs go to the Flatpak installations (`/var`, `~`), not `/usr`.

## Consequences
- The first boot needs network access to finish installing the default apps and the browser. An offline fallback is not built yet.
- Epiphany's dconf defaults in `00-oculus-defaults` no longer apply to the Flatpak. They must move into the app.
- Remote switching in Software and per-origin curation are fork changes, tracked separately.
