# ADR 0033: openbnet, and a GE-Proton and umu shared between game launchers

## Status
Accepted.

## Context
openbnet (GloriousEggroll) is a native Battle.net launcher, GPL-3.0-or-later, without releases or a Flatpak. Lutris, openbnet,
Nexus and Steam can each run GE-Proton; Lutris and openbnet also run umu. A copy per app wastes gigabytes and drifts.

## Decision
- `com.oculusdesktop.Gaming.Proton-GE` and `com.oculusdesktop.Gaming.Umu` are extensions of `com.oculusdesktop.Platform`.
  Apps mount them and find them under `/app`. GE-Proton replaces the Steam-only add-on of ADR 0014.
- umu starts games in Steam's container, where the app's files are at `/run/parent/app`. Lutris and openbnet therefore hand
  it a small tool folder in their own data (made at start by the extension's `oculus-tool`) whose `proton` runs the
  extension's from whichever path exists.
- GE-Proton installs with openbnet and Lutris; it stays optional for Steam. Each app keeps its own Steam Linux
  Runtime and prefixes: no writable folder is shared.
- GE-Proton follows GloriousEggroll's latest release directly (checked against the release's sha512), not Flathub's manifest.
- openbnet follows its upstream `main`, built by a recipe of ours, with patches that are not sent upstream.
- openbnet gets no home folder and no way to run commands on the host.
- Nexus no longer offers the shared GE-Proton (changed 2026-12-24): its 0.6 rewrite only accepts its own verified Standard and
  CachyOS runtimes. Its Microsoft sign-in runs in our own WebKitGTK window (flatpak-remote, `signin/nexus-signin.vala`).
- openbnet's web pane is left out until Fedora packages WPE WebKit 2.54.

## Consequences
- A new upstream release or commit reaches users within a day with nobody having reviewed it.
- A broken patch holds openbnet at the last good build until someone fixes it.
