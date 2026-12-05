# ADR 0009: The Claude app runs its commands on the host

- Status: Proposed

## Context
Claude's Code tab runs a shell, a terminal and `git` for the user's projects. In FlatPark's package of the app
(`com.anthropic.ClaudeDesktop`) those run inside the Flatpak sandbox, so they cannot reach the host's terminal tools, PATH
managers (mise, nvm, cargo), credentials or the user's git configuration. FlatPark's Sdk-based build only papers over this with
a sandbox git, ssh and compilers.

Findings from the shipped app (Claude Desktop 18.35, Claude Code CLI 2.1.337):
- The .deb holds only the Electron app; the Code tab's `claude` CLI is downloaded at run time from `downloads.claude.ai`.
- The CLI takes its shell from `CLAUDE_CODE_SHELL`, then `SHELL`, but only a path containing `bash` or `zsh` that is executable
  inside the sandbox. It runs `<shell> -c -l '<setup>; eval <command>; pwd -P >| <cwd file>'` and sources a snapshot from `~/.claude`.
- The Electron process also runs `git` from `PATH`.

## Decision
- Ship the app from the Oculus Flatpak remote, built on `com.oculusdesktop.Platform` (not the Freedesktop SDK and Electron
  BaseApp), downstream of FlatPark's manifest with an overlay and one launcher patch. The proprietary app stays Flatpak extra data
  (downloaded on the user's machine); the remote stores no Anthropic code.
- **Run the shell, terminal and `git` on the host by default.** The launcher exports `SHELL` and `CLAUDE_CODE_SHELL` as a wrapper
  named `oculus-host-bash` (or `-zsh`, matching the login shell) that starts the host's shell with `flatpak-spawn --host`, in the same
  directory, with the app's environment minus sandbox-only variables. `git` is a shim to the host's. This needs
  `--talk-name=org.freedesktop.Flatpak`, so **the sandbox is not a security boundary for this app**; it is a packaging and update mechanism.
- Cowork's three opt-in overrides (`--device=all`, `--filesystem=host-os:ro`, the portal permission) are granted in the manifest, and
  the OS image ships QEMU, UEFI firmware, virtiofsd and loads `vhost_vsock`.
- Opt-outs stay: revoking the portal permission, or `OCULUS_CLAUDE_SANDBOXED=1`, makes the app use its own sandboxed shell.

## Consequences
- Anything the app (or a compromised update of it) runs has the user's full access; the permission list and the README say so.
  The app is not preinstalled.
- A new Claude Code CLI may change how it picks or invokes its shell. `tests/test_claude_host_exec.py` pins what we rely on; re-check
  after major CLI releases.
- The launcher patch is one line; if FlatPark's wrapper changes so it no longer applies, the build fails loudly instead of shipping an app that
  quietly stays sandboxed.
- Tied to Flatpak's portal: the host helper is `flatpak-spawn`, which is in the Fedora runtime.
