# ADR 0014: Steam on the Oculus runtime

- Status: Proposed

## Context
The Oculus Flatpak remote should offer Steam built on `com.oculusdesktop.Platform`, following Flathub's package. Steam needs a 32-bit userspace, graphics drivers and codecs. Flathub takes those from freedesktop extensions, which are built for a different userspace than our Fedora runtime.

## Decision
- **Flathub's manifest is the source.** `apps/overlays/com.valvesoftware.Steam.yml` adapts it, and a rebuild follows each change on Flathub's `master`.
- **Drift fails the build.** The overlay is strict, and `apps/contracts/com.valvesoftware.Steam.yml` records the parts of upstream we replace. A failed build opens an issue and leaves the last good build published.
- **32-bit userspace is an extension**, `com.oculusdesktop.Platform.Compat.i386`, made from Fedora's i686 packages. The runtime only carries symlinks into the directory where it is mounted. Fedora updates rebuild the extension, not Steam.
- **Codecs and NVIDIA** follow the 64-bit arrangement: OpenH264 from Cisco and the optional Extra Codecs from RPM Fusion are downloaded by the user's machine; `GL32.nvidia-<version>` is installed by `oculus-flatpak-extensions` when this Steam is present.
- **Valve's launcher and steamcmd are not in our image.** The license in Valve's tarball grants no right to redistribute it, so they are `extra-data`, downloaded from Valve at install time.
- **A small loader audit library** (`multiarch-audit.c`, loaded with `LD_AUDIT`) makes Fedora's loader also search `/lib/<triplet>`. The Steam runtime containers run with our loader and share one `ld.so.cache`, which each new container rewrites; freedesktop's loader copes because it searches that directory by itself. Without the library no game starts.
- **Overlay tools are built in** from Fedora (MangoHud, vkBasalt, gamescope, the GameMode client), because Flathub's add-ons are built for the freedesktop runtime. OBS game capture is built from source, 64-bit only.
- **Proton-GE is an optional add-on** that downloads the same release archive Flathub builds against, checked by sha256.
- **Desktop integration** lives in `oculus-settings-daemon`: a menu launcher for each installed game, and Do Not Disturb while GameMode has clients.
- **Steam is still not preinstalled** (ADR 0013).

## Consequences
- People with Flathub's Steam keep it; nothing moves them over. Both use the same app ID and data directory.
- Third-party add-ons built for the freedesktop runtime (for example other Vulkan layers) do not work.
- The overlay needs attention whenever Flathub restructures its manifest.
- We publish a 32-bit userspace of several hundred megabytes that must follow Fedora's security updates.

## Verification
Checked locally in containers with software rendering: the build; installation with the 32-bit extensions; that every 32-bit library resolves; that steamcmd updates itself and runs; that the client updates, re-launches inside the Steam Linux Runtime (so pressure-vessel accepts this layout) and shows its sign-in window; that the 32-bit and 64-bit Extra Codecs load ahead of the runtime's libraries; and the Proton-GE add-on's layout.

Reported by the first real-use test and fixed: Cyberpunk 2077 did not launch, with either Proton, for the reason above. The failure and the fix were reproduced in a container with Steam Linux Runtime 4.0, and Cyberpunk then launched with the Proton-GE add-on on a laptop with NVIDIA graphics (driver 620.70.10).

Not yet verified, and required before this is accepted: a 32-bit game, Valve's own Proton since the fix, which GPU games render on, sound, controllers, and the overlay tools inside a game.

The desktop integration was checked in a virtual machine with a made-up Steam library and the real GameMode service: launchers appear and disappear with games, with Steam and with the setting; Do Not Disturb follows a GameMode client and leaves the user's own choice alone; and the Settings switch works. The launcher reader was also run, read-only, over a real library. Not tried: starting a game from its launcher.

Found on the way and fixed, affecting every Oculus app: Fedora's codec and video-decode extension points were never mounted (they named no version, so Flatpak looked for the Oculus branch), and Extra Codecs unpacked where nothing looked.
