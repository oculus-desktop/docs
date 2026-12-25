# ADR 0045: Skills for coding agents

## Status
Accepted (2026-12-24). Built; not yet released.

## Context
Oculus starts coding agents ([ADR 0041](0041-local-ai-and-agents.md)) but told them nothing about the system. An agent
asked to install a program or change a setting acted as on an ordinary Fedora, which has a writable `/usr`. Omarchy
ships skills that describe its system and links them into every agent.

## Decision
- **Skills ship with `oculus-agent`** in `/usr/share/oculus/skills`: `oculus` (settings, apps, developer tools, updates,
  supervised accounts), `oculus-diagnose-crash`, `oculus-report`, `oculus-make-app` and `oculus-make-game`.
- **Copied, then linked.** `oculus-agent --sync-skills` copies them to `~/.local/share/oculus/skills` and makes relative
  links from `~/.claude/skills` and `~/.agents/skills`, and from the folders of Qwen Code, Goose and Antigravity once
  they exist. Agent apps in Flatpak and toolboxes have their own `/usr` but share the home, so a link into `/usr` would
  break there. An entry the person made is never replaced.
- **When.** At login (a user unit, so existing accounts get them), before an agent is installed or started, and when the
  setting or the AI switch changes in Settings.
- **Not given** with AI off, to a supervised account without agents, or with `system-skills` off. They are then removed.
- **No global instructions.** Nothing is written to `AGENTS.md`, `CLAUDE.md` or any agent's settings or permissions.
- **Kept true by the build.** The OS image build fails when a skill names a command, settings schema or system file that
  the image does not have (`os-image/ci/check-agent-skills.sh`).
- **Reports** are drafted by the agent and opened with `com.oculusdesktop.feedback --draft`. Only the person posts.
  Everything in the image or from the Oculus app source is in scope, whoever wrote it, so Feedback lists all of it.

## Not included
- Operating apps or a browser on the person's behalf (Omarchy's `computer` and `browser` skills): needs its own design.
- A skill for writing panel plugins, which follows the work on running Omarchy plugins.

## Consequences
- A change to a setting, command or path that a skill names needs the skill changed with it.
- Anything that can write to the home folder can already change what an agent is told; the copies are overwritten at
  every sync.
