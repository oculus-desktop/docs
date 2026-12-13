# ADR 0019: Discord on the Oculus runtime

- Status: Proposed

## Context
The Oculus remote is the only default remote (ADR 0005), so people who want Discord have to switch Flathub on. Discord is rewriting its desktop client in Rust (Phoenix). In December 2026 Phoenix is in early access on Windows, macOS, iOS and Android only, with no date for Linux, and Discord staff have said Electron support ends early in 2027. Discord's terms do not allow redistributing its client.

## Decision
- **Ship the Electron client now**, as `com.discordapp.Discord`, not preinstalled. Phoenix is to replace it under the same app ID, so user data carries over.
- **Flathub's manifest is the source**, rebuilt on `com.oculusdesktop.Platform` whenever Flathub's `master` moves.
- **No Discord program files in our image.** Each of Flathub's downloads of the client is `extra-data`, fetched from Discord by the user's machine; `apply_extra` unpacks and adjusts it. Flathub's Linux bootstrapper package is still downloaded at build time, for its menu entry only.
- **Drift fails the build.** The overlay is strict, and the contract records Flathub's build commands and permissions.
- **Flathub's permissions are kept**: no host filesystem access.

## Consequences
- Installing downloads about 190 MB from Discord. If Discord removes a release that is still published here, installs fail until the next rebuild.
- `apply_extra.sh` is a copy of Flathub's steps and has to be kept in step with them.
- Flathub's packaging repository states no license, although apps here are meant to have openly licensed recipes. We use its launcher script and update-disabling script unchanged.
- Flathub users of Discord keep it; both use the same app ID and data directory.

## Phoenix
A Flathub user's test found that Phoenix's CEF component does not start under Flatpak (no user namespaces, also with zypak). Sign-in's human check depends on it. It has to work before we switch.
