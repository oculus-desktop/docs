# ADR 0039: Local AI and agents

## Status
Proposed.

## Context
The only model in Oculus today is Whisper, run by Myna for dictation (ADR 0037). Omarchy 4.6 now ships local AI as a
feature: image, video and music generation, endless generated music, and an arcade of games that coding agents build,
plus coding agents (Claude Code, OpenCode, Codex) and a default-agent setting. Most of it is shell launchers, and its apps
report "no model fits" on small GPUs.

Oculus has what that approach lacks: a device policy that picks the Intel NPU, then CUDA on mains power, then the CPU
(ADR 0037); our own package pipeline; Strata snapshots (ADR 0032); Contractor and polkit (ADR 0029); Family approvals and
malcontent (ADR 0021); the activity history; and our own office apps, browser and mail apps.

Test machines: the desktop has an RTX 5060 Ti (16 GB), 62 GB RAM and an Intel NPU. The laptop has an RTX 4070 Laptop
(8 GB), 31 GB RAM and no NPU.

## Decision
- **New services and applications are written in Vala.** That covers `oculus-models`, Drift, Atelier, Cabinet, Marble
  and the Settings > AI page, as for our other services and apps. Code that has to be C or C++ (llama.cpp, OpenVINO GenAI,
  the image and music runners) stays behind a small Vala-facing interface, such as a VAPI or a helper process the service
  starts. Existing C and Rust pieces (the Craft engine crates) stay as they are; the Epiphany fork is moved to Vala in stages
  ([ADR 0040](0040-oculus-web.md)).
- **One shared model service, `oculus-models`**, a per-user daemon on `$XDG_RUNTIME_DIR/oculus-models`. It speaks an
  OpenAI-compatible API, and an Ollama-compatible one for existing tools. It is an RPM in the image. It reuses Myna's
  engine choice and its sysfs power check, and unloads an idle model after 30 seconds. Backends come from our own
  packages, with nothing from PyPI: llama.cpp (Vulkan and CUDA), OpenVINO GenAI for the NPU, and image and music runners.
- **Models are never in the image.** A model downloads only when a user turns a feature on or picks it, into
  `~/.local/share/oculus-models`.
- **Model mirror on our ghcr.** Each model whose licence allows redistribution is published as a signed OCI artifact:
  weights as layers (split, because ghcr limits layer size) and a manifest with memory need, supported devices, licence
  and source URL. The service pulls them with the same tools as containers (skopeo or podman). A daily job follows the
  upstream model repositories, converts when needed (OpenVINO IR, GGUF quantizations), publishes a new tag and opens an
  issue if conversion fails. The service offers updates in Settings > AI and never replaces a model silently. A model
  whose licence forbids redistribution is downloaded from its source and the manifest says so.
- **Fit check before download.** The catalog says which models fit this PC, counting system RAM for offloading as well as
  GPU memory, and offers a smaller model instead of failing. The catalog is data, so it changes without an image update.
- **Agent controls.** Settings > AI > Agents sets the default agent. Super+A opens it in Terminal. Terminal and Code get an
  agent profile whose environment points at the local endpoint. Before an agent runs in auto-approve mode, take a Strata
  snapshot of the home folder and offer to undo the session afterward. A panel tray lists running agents with a stop
  button, and the activity history records them. Risky actions go through Contractor and polkit, never silently. Agents
  run on the host (ADR 0009).
- **Creative apps are Flatpaks** from our remote, not part of the image: **Drift** (endless music by genre), **Atelier**
  (images, then music, then short video) and **Cabinet** (web games an agent builds in a project folder, shown in a
  sandbox with no network). They never use the GPU themselves; each gets only `--filesystem=xdg-run/oculus-models` and its
  own Music or Pictures folder.
- **AI in our own apps.** Quill, Cellmere, Lectern, Mail and Stamp get an Ask panel, and Oculus Web (our fork of Epiphany,
  moving to Granite 9 and the ID `com.oculusdesktop.web`) gets page tools. A model only suggests: edits arrive as
  suggestions the user accepts or rejects, drafts open for the user to send, and the model never sends, deletes or moves
  mail. Mail and web page text is treated as untrusted data and gives the model no tools. Private windows send nothing,
  and encrypted mail stays local.
- **Marble** is a new shared UI library on top of Granite for Oculus-specific widgets (the Ask panel, the model prompts and
  the status and agent-tray widgets), with `oculus-marble6` (GTK3, for Mail and Files), `oculus-marble7` and
  `oculus-marble9`, plus a toolkit-free `oculus-marble-core` that holds the socket client.
- **Nothing goes to a cloud model** unless the user signs in to one in Settings > AI. Cloud agents (Claude Code, Codex)
  use their own sign-in and are not part of the catalog.
- **Cloud providers are optional and off by default.** Paid remote models (Claude, OpenAI, Gemini) can be added in
  Settings > AI with a per-provider switch. Sign-in goes through the provider's own flow and the token is kept in the
  keyring (oo7), never in a file. `oculus-models` forwards requests to a provider only for a model the user named, with
  the provider's name shown in the Ask panel next to where it runs. Agents that bring their own login (Claude Code, Codex,
  Antigravity's agent) keep using it; the Antigravity IDE's commands run on the host (ADR 0012). Encrypted mail and
  private browser windows never go to a cloud provider, and on a child account a provider is off until a parent turns it
  on. Not built: no provider layer exists yet, and each provider's terms for tokens used this way must be checked first.
- **One switch, per user.** `com.oculusdesktop.ai` `enabled` (GSettings, default on) turns every AI feature on or off for an
  account, in Settings > AI. When off, nothing AI-related is visible: apps leave out their Ask panes, buttons, menu items and
  shortcuts (Marble's `AiGate`), the creative apps (Drift, Atelier, Cabinet) quit at start without a window, the panel
  indicators and the agent shortcut disappear, `oculus-agent` refuses to run, and launchers hide entries marked
  `X-Oculus-RequiresAI=true`. The model service refuses every request except `/oculus/v1/status` and refuses installs.
  Native apps read the key; Flatpaks ask the service over their socket (`--talk-name=com.oculusdesktop.Models1` lets them
  start it). Family turns it off for a child account until a parent allows it.
- **Family.** Every AI feature is off by default on child accounts. A parent enables each one through the Family
  approval flow, and malcontent restrictions apply to the creative apps and the agent launcher. Model downloads on a
  child account need approval.

## Launch catalog
Names and sizes come from secondary sources and must be checked against each model card and licence before mirroring.
- Chat and general agent, about 8 GB: a Gemma 4 12B build (reported Apache 2.0).
- Coding agent: Devstral Small 2 at 16 GB, a Qwen3 8B model at 8 GB, and a larger Qwen-family model at 24 GB and above.
- NPU: a small OpenVINO-converted model for light jobs. It is never the coding default.
- Speech: Whisper small, through Myna.
- Music: ACE-Step 1.5 Turbo (about 8 GiB).
- Images: FLUX.2 Klein 4B and Z-Image Turbo, only the variants whose licence is confirmed.
- Video: Wan 2.2 TI2V-5B (reported Apache 2.0, fits 8 GB with offloading, slow on the laptop). Not HunyuanVideo 1.5
  (restrictive licence) or the 25 GiB MiniMax H3.

## Consequences
- The image gains the service, its backends and their runtimes. Models and creative apps add nothing to it.
- Maintaining a model mirror means conversion jobs, signing, storage on ghcr and a licence check per model.
- Oculus Web on Granite 9 is a large, separate project, because Epiphany is written in C against libadwaita. The AI panel
  waits for it so it is not written twice. Mail (Granite 6) needs the GTK3 build of Marble.
- Inference backends are not Vala, so each needs a thin binding or helper process and its own tests.
- A new Marble package set must stay in step across Granite 6, 7 and 9.
- Not yet measured: laptop battery cost of GPU inference (so GPU use on battery stays off), real speed of video
  generation on 8 GB, and whether renaming Epiphany carries all profile data across.
- Open: licences of FLUX.2, Z-Image Turbo and the music models; ghcr storage and bandwidth limits for multi-GiB blobs; the
  names Drift, Atelier and Cabinet against existing Flatpaks and trademarks.
