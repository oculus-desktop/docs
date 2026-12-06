# ADR 0012: The Antigravity IDE runs its terminal and git on the host

- Status: Proposed

## Context
Antigravity IDE (Google) is a VS Code-based Electron app with an agent that runs commands in the integrated terminal. In a Flatpak
sandbox those commands cannot reach the host's tools, PATH managers (mise, nvm, cargo), credentials or git configuration. This is
the same problem ADR 0009 solves for Claude. FlatPark already packages the IDE (`registry/com.google.AntigravityIDE`, extra data;
Flathub has no package).

## Decision
- Ship it from the Oculus Flatpak remote, built on `com.oculusdesktop.Platform` and downstream of FlatPark's manifest, with an
  overlay and a one-line launcher patch. The proprietary app stays extra data, downloaded on the user's machine.
- **Run the terminal and `git` on the host by default**, with the helper of ADR 0009: the launcher evals
  `oculus-host-exec setup antigravity`, which exports `SHELL` as `oculus-host-bash` (or `-zsh`); `/app/bin/git` is a shim to the host's.
  Unlike Claude, no `CLAUDE_CODE_SHELL` is set. This needs `--talk-name=org.freedesktop.Flatpak`, so **the sandbox is not a security
  boundary for this app**.
- No Cowork overrides (`--device=all`, `host-os:ro`). Opt-outs: revoke the portal permission or set `OCULUS_HOST_EXEC=0`.
- Not preinstalled.

## Consequences
- Anything the IDE, its agent or a compromised update runs has the user's full access; the permission list and README say so.
- A new IDE build may change how its terminal picks a shell or finds git; re-check after major releases.
- If FlatPark's wrapper changes so the patch no longer applies, the build fails instead of shipping a silently sandboxed app.
