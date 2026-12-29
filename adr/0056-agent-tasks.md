# ADR 0056: Apps can give an agent a task in the background

## Status
Accepted (2026-12-28).

## Context
A sandboxed app could ask for an agent only by opening an `oculus-agent://` link, which shows a terminal and waits for
the person (ADR 0041). An app that wants work done while the person does something else, such as a first pass over a
pull request in Lookout, had no way to ask for it. Running the agent itself would need the app to start host programs.

## Decision
- **`oculus-agent` offers `com.oculusdesktop.AgentTasks` on the session bus.** An app hands over a title, a prompt and a
  folder (as a file descriptor), and gets back the agent's answer and the files it left in `/out`. The service knows
  nothing about what the work is: anything about code, reviews or documents stays in the app.
- **It is plain D-Bus.** No App Services feature, portal, policy file or signing. A Flatpak needs only
  `--talk-name=com.oculusdesktop.AgentTasks`.
- **The person is asked first**, in the service's own dialog naming the app: allow this time, always, or not at all.
  AI Settings lists the apps always allowed, each with Remove. Supervised accounts and accounts with AI off are refused.
- **The service only takes sandboxed callers**, told apart by their `.flatpak-info` (ADR 0016).
- **The agent works on a layer over the folder.** The folder is read-only underneath a private writable layer, and the
  person's home is not mounted. Both the layer and `/out` live in `/var/tmp` and are removed when the task ends.
- **A task that runs programs has the internet**, so that builds can fetch packages, in a network of its own (`pasta`)
  with firewall rules that shut out this computer and the local network. A task without programs reaches only the
  agent's vendor, as `--ask` does.
- **Installed tools are lent, not copied.** `task-tools.json` names the toolchains a task may read and the download
  caches it may read with a private writable layer of its own.
- **Limits**: two tasks at once, 30 minutes, half of memory, 4096 processes. Each running task is listed in the panel's
  agents indicator with a stop button.
- **Claude Code, Codex and Antigravity** can take tasks. An agent can when its `agents.json` entry has a `task` block.
- **The model is a choice, per agent.** `oculus-agent` keeps it in the `models` setting (`cloud:ID`, `local:ID`, or
  nothing for the agent's own), which AI Settings and the panel change. `ListModels` and the `model` option let an app
  choose for one task. Lists come from the agents themselves and the model service, not from a table of ours.
- **A task with a local model gets no sign-in.** Claude Code and Codex can run one. The sandbox reaches the model
  service only through a gate that allows the inference routes and writes the chosen model into every request, so the
  task cannot use the person's cloud providers through it.

## Consequences
- What the app hands over goes to the agent's vendor, unless the task runs a local model. The dialog says which.
- **The agent's sign-in is inside the sandbox.** With programs allowed, code the agent runs, including code from the
  folder it was given, could read it and send it anywhere. The service takes the tokens out of the answer and the result
  files, which does nothing against the network. Keeping the sign-in outside, by adding it to requests as they leave, is
  still to be done.
- The same code can read the lent download caches, which may hold private packages.
- Code from the folder runs on the person's computer. The sandbox is bubblewrap, not a virtual machine.
- Tools installed only in a toolbox or container are not there.
- Tasks and their results are kept in memory: a restart of the service forgets them.
- An app must cope with a system that does not have the service, by asking the bus to start it.
