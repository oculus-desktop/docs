# Oculus Desktop docs

Architecture Decision Records (ADRs), design specs and user/developer documentation for [Oculus Desktop](https://github.com/oculus-desktop).

## Index

| Doc | Topic |
|---|---|
| [ADR 0001](adr/0001-fedora-bootc-base.md) | `fedora-bootc` and `composefs` as the base |
| [ADR 0002](adr/0002-pantheon-desktop-stack.md) | Pantheon from our own repositories and dconf layering |
| [ADR 0003](adr/0003-epiphany-default-browser.md) | Epiphany as the only preinstalled browser, and the Widevine boundary |
| [ADR 0004](adr/0004-modern-system-primitives.md) | kmscon, ntsync, systemd-homed, oo7, malcontent, stratis, podman |
| [ADR 0007](adr/0007-gaming-and-wayland-protocols.md) | tuned-ppd, gamemode, and Wayland protocol work in gala |
| [ADR 0008](adr/0008-stable-image-layers.md) | Tiered, reproducible image layers so updates ship only what changed |
| [ADR 0009](adr/0009-claude-runs-commands-on-the-host.md) | The Claude app runs its shell, terminal and git on the host |
| [ADR 0010](adr/0010-developer-platform.md) | Developer platform: git tooling, SSH agent, local HTTPS CA, rootless Docker, mise |
| [ADR 0012](adr/0012-antigravity-runs-commands-on-the-host.md) | The Antigravity IDE runs its terminal and git on the host |
| [ADR 0013](adr/0013-game-controllers.md) | Game controller support |
| [ADR 0014](adr/0014-steam.md) | Steam on the Oculus runtime |
| [ADR 0029](adr/0029-flatpak-contracts.md) | Contractor actions from Flatpak apps, and Archives |
| [ADR 0031](adr/0031-flatpak-app-services.md) | Services that a Flatpak ships |
| [ADR 0032](adr/0032-strata.md) | Strata, snapshots of the home folder |
| [ADR 0037](adr/0037-dictation-myna.md) | Dictation with Myna: engine choice, packages, interface |
| [ADR 0040](adr/0040-oculus-web.md) | Oculus Web, from Epiphany, on Granite 9, and the move from GNOME Web |
| [ADR 0041](adr/0041-local-ai-and-agents.md) | Local AI and agents: model service, model mirror, agent controls, creative apps, Marble |
| [ADR 0044](adr/0044-feedback-ai-investigation.md) | AI investigation in Feedback: engines, read-only agents, scrubbing, filing with gh |
| [ADR 0047](adr/0047-oculus-mail.md) | Oculus Mail: from elementary Mail to GTK 4, saved mail first |
| [ADR 0048](adr/0048-passkeys.md) | Passkeys: the Credential portal, our service behind it, TPM keys, security keys and phones |
| [ADR 0049](adr/0049-oculus-accounts.md) | Oculus Desktop accounts in Online Accounts, with a token of its own for every app |
| [ADR 0050](adr/0050-panel-plugins.md) | Panel plugins: Omarchy bar plugins, unmodified and sandboxed |
| [ADR 0051](adr/0051-themes.md) | Desktop themes: Watson, Stained Glass and Tokyo, their wallpapers, and how a theme reaches each kind of app |
| [ADR 0052](adr/0052-ai-inbox.md) | AI Inbox in Mail: to-dos and topics from the last week, made by the model on this computer |
| [ADR 0053](adr/0053-oculus-photos.md) | Oculus Photos: from elementary Photos to GTK 4 and Granite 9 |
| [ADR 0054](adr/0054-sandboxed-panel-indicators.md) | Panel indicators that run inside a Flatpak |
| [ADR 0055](adr/0055-files-gtk4-shared-controls.md) | Files on GTK 4, and the file and navigation controls apps share in Marble |
| [ADR 0056](adr/0056-agent-tasks.md) | Apps can give an agent a task in the background |
| [ADR 0057](adr/0057-granite-9-default.md) | Granite 9 is the default, and specs live with their source |
| [Release pipeline](release-pipeline.md) | Dispatch chain from component repositories to the installer ISO and the website |

## Writing an ADR
Copy the structure of an existing ADR: **Status, Context, Decision, Consequences**. Number sequentially. Never rewrite history. Supersede an ADR with a new one.

## Previewing locally
The docs are plain Markdown and render on GitHub. To preview as a site:

```bash
podman run --rm -it -p 8000:8000 -v "$PWD":/docs:Z docker.io/squidfunk/mkdocs-material
```

This needs an `mkdocs.yml`, which can be added when a site is wanted. Until then, any Markdown viewer works.
