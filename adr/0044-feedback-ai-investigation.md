# ADR 0044: AI investigation in Feedback

## Status
Accepted (2026-12-24). Built; not yet released.

## Context
Reports from Feedback often lack the logs, the crash and the steps a maintainer needs, and the person rarely knows where
to find them. The issue form was filled in a browser. People may already have a coding agent, a local model, a stronger
paired computer ([ADR 0043](0043-paired-computers.md)) or a cloud provider ([ADR 0041](0041-local-ai-and-agents.md)).

## Decision
- **Filing** uses the person's own `gh` sign-in. The report follows the os-image bug form and is shown in full,
  editable, before a Post button. Nothing is posted otherwise.
- **AI is optional** and offered only when AI is on for the account. Every AI-assisted report goes to
  `oculus-desktop/os-image`, whatever the component, and names the app's own tracker so it can be forwarded.
- **Engines**, best first: Claude Code or Codex when installed and signed in (and a parent allows agents), a paired
  computer's better model, this PC's best model, then other local and cloud models. When this PC could run a better
  debugging model than it has, Feedback offers to install it. The catalog's `debug_rank` decides what is better.
- **Built-in models** get read-only tools (system, app, journal, crash list, backtrace, ask the person). The tools run
  on this PC even when the model runs elsewhere.
- **Coding agents** run headless and read-only. Each turn ends in a fixed JSON shape, a question or the report, and an
  answer resumes the session. Claude Code gets no user settings or MCP servers, a deny list for keys and keyrings, and
  a `PreToolUse` hook (`oculus-feedback --check-command`) that allows single read-only commands only. Codex runs without
  the person's config, under a permission profile with no writes, no network and the same keys and sign-ins denied by
  their real paths (its plain read-only sandbox lets every file be read).
- **Privacy.** Names, host name, home paths, addresses, IDs, keys and tokens are removed from what reaches a model
  service and again from the finished report. Only log lines about the component are collected without an AI choosing
  them, never other programs' warnings. Coding agents read unscrubbed files and send what they read to their provider;
  Feedback asks first and says so. Cloud and paired models ask through the usual consent sheet.
- **Source code.** For a component Oculus builds, Feedback fetches its public repository from GitHub (the installed release's
  tag, else the newest code) and finds the program's functions from the crash stack in it. The engine can search and read
  it. A file and line it names go in the report only when Feedback finds them there, with the line quoted and linked at the
  commit that was read; the reason given beside them is the engine's and may be wrong.
- **What the report says.** Steps to reproduce come only from what the person said and answered. The report names the
  model or coding agent that investigated and where it ran, without a paired computer's name.

## Consequences
- Scrubbing is pattern matching and can miss things; the review page is the real safeguard, and the tracker is public.
- A log line holds whatever a program wrote, so it can carry instructions aimed at the model. The tools cannot change
  anything, and nothing is sent without the person's click.
- Apps without a `bugtracker` URL in their metainfo are not listed.
