# ADR 0041: Local AI and agents

## Status
Accepted (2026-12-23). Still open: the licences and names listed under Consequences, a real-install check of the published packages, Family approvals for each AI feature, the laptop's battery cost, and the cloud provider layer (not built). Tools for actions, the model switcher and paired computers are planned separately (ADR 0042 and 0043, not yet written).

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
  and the AI Settings page, as for our other services and apps. Code that has to be C or C++ (llama.cpp, OpenVINO GenAI,
  the image and music runners) stays behind a small Vala-facing interface, such as a VAPI or a helper process the service
  starts. Existing C and Rust pieces (the Craft engine crates) stay as they are; the Epiphany-derived browser is moved to Vala in stages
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
  issue if conversion fails. The service offers updates in AI Settings and never replaces a model silently. A model
  whose licence forbids redistribution is downloaded from its source and the manifest says so.
- **Fit check before download.** The catalog says which models fit this PC, counting system RAM for offloading as well as
  GPU memory, and offers a smaller model instead of failing. The catalog is data, so it changes without an image update.
- **Agent controls.** AI Settings > Agents sets the default agent. Super+A opens it in Terminal. Terminal and Code get an
  agent profile whose environment points at the local endpoint. Before an agent runs in auto-approve mode, take a Strata
  snapshot of the home folder and offer to undo the session afterward. A panel tray lists running agents with a stop
  button, and the activity history records them. Risky actions go through Contractor and polkit, never silently. Agents
  run on the host (ADR 0009).
- **Apps ask for an agent with a link.** A sandboxed app cannot start programs, so it opens `oculus-agent://`. Cabinet
  names a game folder inside `~/Cabinet`. `oculus-agent://ask` names a git checkout inside the home, one of its remotes
  and a first message, for apps that show work on a repository (such as Lookout). A web page can open such a link too,
  so the terminal shows the folder and the whole message, starts nothing without a yes, and never runs that agent
  without asking.
- **Usage limits in the panel.** The panel indicator shows each installed agent's subscription limits and chooses the
  default agent. To read them, `oculus-agent --usage` sends each agent's own stored sign-in to that agent's vendor only,
  or runs the agent's own command. It never writes or renews a sign-in, and follows no redirects. These interfaces are
  mostly undocumented (the methods follow Omarchy's), so one that changes only leaves that agent without figures.
- **Creative apps are Flatpaks** from our remote, not part of the image: **Drift** (endless music by genre), **Atelier**
  (images, then music, then short video) and **Cabinet** (web games an agent builds in a project folder, shown in a
  sandbox with no network). They never use the GPU themselves; each gets only `--filesystem=xdg-run/oculus-models` and its
  own Music or Pictures folder.
- **AI in our own apps.** Quill, Cellmere, Lectern, Mail and Stamp get an Ask panel, and Oculus Web (from Epiphany,
  moving to Granite 9 and the ID `com.oculusdesktop.web`) gets page tools. A model only suggests: edits arrive as
  suggestions the user accepts or rejects, drafts open for the user to send, and the model never sends, deletes or moves
  mail. Mail and web page text is treated as untrusted data and gives the model no tools. Private windows send nothing,
  and encrypted mail stays local.
- **Marble** is a new shared UI library on top of Granite for Oculus-specific widgets (the Ask panel, the model prompts and
  the status and agent-tray widgets), with `oculus-marble6` (GTK3, for Mail and Files), `oculus-marble7` and
  `oculus-marble9`, plus a toolkit-free `oculus-marble-core` that holds the socket client.
- **Nothing goes to a cloud model** unless the user signs in to one in AI Settings. Cloud agents (Claude Code, Codex)
  use their own sign-in and are not part of the catalog.
- **Cloud providers are optional and off by default.** Paid remote models (Claude, OpenAI, Gemini) can be added in
  AI Settings with a per-provider switch. Sign-in goes through the provider's own flow and the token is kept in the
  keyring (oo7), never in a file. `oculus-models` forwards requests to a provider only for a model the user named, with
  the provider's name shown in the Ask panel next to where it runs. Agents that bring their own login (Claude Code, Codex,
  Antigravity's agent) keep using it; the Antigravity IDE's commands run on the host (ADR 0012). Encrypted mail and
  private browser windows never go to a cloud provider, and on a child account a provider is off until a parent turns it
  on. Not built: no provider layer exists yet, and each provider's terms for tokens used this way must be checked first.
- **One switch, per user.** `com.oculusdesktop.ai` `enabled` (GSettings, default on) turns every AI feature on or off for an
  account, in AI Settings. When off, nothing AI-related is visible: apps leave out their Ask panes, buttons, menu items and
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

### Models for investigating bug reports (2026-12-24)
Feedback investigates a report with the model itself when no coding agent is there. The catalog gives each model that
passed a `debug_rank` (higher is better), reported only on a PC whose graphics memory reaches the model's tier. All run
at a 32k context.

The test was eight real cases from one PC (crash backtraces and journal errors with a known cause, one of which cannot be
determined from the logs), each three times (once for Qwen3.8, too slow on this card for more), with tools to read the journal and crashes and to ask the user. A report
scores 1 for the right cause, 0.5 for part of it. A tier's model has to find causes at least as often as the tier below.
It was graded by hand by one reader, not blind, so differences of a point or two mean nothing.

| Graphics memory | Model | Download | Score of 24 | On an RTX 5060 Ti 16 GB |
|---|---|---|---|---|
| 8 GB | Qwen3.5-9B Q4_K_M | 5.7 GB | 19.5 | about 6 GB of graphics memory |
| 12 GB | Gemma 4 12B QAT | 7.0 GB | 19.5 | about 9 GB |
| 16 GB, 48 GB of memory or more | Qwen4-35B-A3B Q4_K_M | 33 GB | 22 | partly in memory (about 20 GB), 46 tokens a second |
| 24 GB | Qwen3.8-27B Q4_K_XL | 17.7 GB | 7.5 of 8, one pass | partly in memory, 5 tokens a second: not offered below 24 GB |

A 16 GB PC without that much memory gets Gemma. Qwen3.8's tier is from its size: no 24 GB card was tried.

Not taken:
- **gpt-oss-20b** scored 13.5. It also fails with a llama.cpp parse error unless its reasoning is sent back with its tool
  calls (10 of 24 runs failed without that; Marble 1.4 drops it).
- **Muse Glimmer 1.5 30B** was stopped after one case: about 5 tokens a second on 16 GB, and its usage policy bars people
  under 18, which a shared family PC cannot promise.

Two things any client of these models must do: send `reasoning_content` back with the tool calls it came with, and offer
no tools in the last round, so the answer is a report (Gemma ran out of rounds in 6 of 24 runs otherwise).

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

## Inline code completions in Code (design, not built)
Ghost-text suggestions as you type in `oculus-code`, from the local model service. Checked against the repo on
2026-12-23; nothing here is implemented.

**What the repo gives us.**
- The service already forwards `POST /v1/completions` to `llama-server` unchanged (`oculus-models/src/Proxy.vala`), so a
  raw prompt with fill-in-the-middle (FIM) tokens works with no service change. Chat completions are the wrong tool: a
  chat template wraps the prompt and the model answers in prose.
- The editor widget is GtkSourceView 5 (SDK 27.0). It has `CompletionProvider` (a popup list, which Code already uses
  for the LSP and word plugins) but **no inline or ghost-text API**. Ghost text is ours to draw.
- Code has no Marble dependency yet. `marble-core-1` (the socket client and `AiGate`, toolkit-free) is what it needs;
  `marble-7` widgets are not needed. The Flatpak needs `--filesystem=xdg-run/oculus-models` and
  `--talk-name=com.oculusdesktop.Models1`, as Quill has.
- The catalog has no model that is known to do FIM. `qwen3-8b` (kind `coding`) and `devstral-small-2` are instruct
  models, and neither is verified for FIM tokens. Their size is also wrong for typing latency.

**Models.** Add a catalog kind `completion`, and one or two entries of a code base model that was trained with FIM:
a Qwen2.5-Coder 1.5B (Apache 2.0; about 1 GiB at Q4) as the default, and a 7B for PCs with a 16 GB GPU. The 3B is
under a research licence and is not used. Entries stay `"verified": false` until the card, the FIM tokens and the licence
are checked. The FIM tokens belong in the catalog entry (`fim: {prefix, suffix, middle}`), not in Code, so a different
model family needs no Code update. `find_chat_model` takes the first `chat` or `coding` model, but falls back to any kind except music, image and
video, so it must also skip `completion`, or Ask would use the small base model when it is the only one installed.
The service holds one model at a time and swaps on request. With a chat model and a completion model both in use,
every keystroke pause would unload the chat model. **Open:** either let the service keep a second, small `llama-server`
(the 1.5B model needs about 1.5 GiB), or use the one coding model for both. The first is the recommendation; it changes
the service and its tests, so it is its own step.

**Request.** `POST /v1/completions` with `{model, prompt: <|fim_prefix|>…<|fim_suffix|>…<|fim_middle|>, max_tokens: 64,
temperature: 0, stop: [...], stream: true}`. Stops: the FIM end tokens, a blank line after a statement is complete, and
the first line only in the first slice. Cancel the request (the `Cancellable` already in `ModelsClient`) on the next
keystroke, so llama-server stops decoding.

**Latency and debounce.** The goal is first text within about 300 ms of a pause. Wait 250 ms after the last edit
(restarting on each edit), then ask. Do not ask while the completion popup is open, with a selection, in the middle of a
word that the LSP is still completing, in a read-only or locked document, or when the service answered 403. Keep the window
at 1,500 characters before the cursor and 500 after (about 600 tokens), so prompt processing stays within budget on
the CPU. Show nothing when the answer is empty or the cursor has moved. An answer that arrives later than 2 s is dropped.

**What leaves the editor.** Only the current document: the text around the cursor and the language name. Never other
files, the project tree or the git state. No cross-file context in the first version; if added later it is opt-in per
project and says what it sends. The request goes over the user's own socket and nowhere else. No completion for:
a file that git ignores (`MonitoredRepository.path_is_ignored`), files named `.env*`, `*.pem`, `*.key`, `id_*`, `*secret*`
or `*credentials*`, files outside a project that Code did not open from disk (unsaved scratch is allowed), and any
document whose language is "text" or a lock file. These are not completed at all, so their text is never sent. Nothing is logged:
no prompts, no suggestions.

**Hiding.** Everything sits behind `Marble.AiGate.get_default ().available`. When it is false, the controller does not
exist: no request, no ghost text, no preference row in Code's settings, no shortcut. The toggle itself ("Inline
completions", default on once AI is on) is a Code setting under that gate. It starts false, so nothing is sent before
the gate has answered. A child account has AI off until a parent allows it, so it gets none.

**Device and battery.** The service decides the placement (ADR 0037): NPU, else GPU on mains, else CPU. A 1.5B model
on the CPU is usable (short windows, 64 tokens). Rules on top: on battery, completions are **off by default** and
the setting says why; the first request after the model is not loaded is not made (loading takes seconds): the loaded
state comes from `GetLoaded` / `LoadedChanged`, and the first completion is requested only when the user has turned
completions on, so the model is loaded by the first pause, not by opening a file. The model idles out after 30 s
as for every model. A request in flight when the service says the GPU is on battery is allowed to finish.

**Ghost text in the editor.** Draw one line of grey text after the cursor by overriding `Gtk.TextView.snapshot_layer`
(`ABOVE_TEXT`) in `SourceView`, using a Pango layout in the theme's comment colour. Tab accepts, Escape or any other
edit clears it, and Ctrl+Right accepts one word. Accepting inserts through the normal buffer path (one undo step).
Multi-line suggestions would have to shift the lines below, which a drawn overlay cannot do, so the first slice
shows only the first line. A later slice may insert the text into the buffer as tagged, uncommitted text. The popup
(`CompletionProvider` with one proposal) is the fallback and needs no drawing, but it looks like the LSP list and
steals Tab.

**Testing without a GPU.**
- Request builder, window cut, filters (ignored, secret names) and debounce: unit tests in Vala with no widget.
- The client against `fake-llama-server.py` (already in `oculus-models/tests`), extended with a `/v1/completions`
  answer that echoes the FIM prompt, so the test can assert that the prompt holds the current file only.
- A real 0.5B Qwen model on CPU (`.build/real-model/`) for one smoke test that the path works end to end. It is
  not a FIM model, so it proves the path and not the quality. Quality is judged on the desktop and laptop by hand.
- Ghost text drawing and Tab accepts: off-screen GUI test (`.build/offscreen.sh`), with a stub that answers at once.
- Gate: with `OCULUS_MODELS_SOCKET` pointing at a stub that answers `enabled: false`, no request is made.

**First slice (recommended).** In this order: (1) catalog `completion` kind and the `fim` fields, plus
`find_chat_model` skipping it; (2) Marble `ModelsClient.complete (model, prefix, suffix, max_tokens, cancel)`; (3) in Code,
a `Completions` service object with the filters, debounce and gate, tested without widgets; (4) first-line ghost text
in `SourceView`, Tab to accept. Not in the slice: a second resident model, multi-line text, other files as context,
telemetry, per-language tuning.

## Status of the build (2026-12-23)
What exists and what was found when it ran against real models.

**Two models in memory.** The service now tracks each model it runs (own server, socket `llama-<id>.sock` and idle timer).
A second model starts beside the first when it still runs where it would alone with what the first leaves free (RAM, and
VRAM for GPU placements), up to two (`OCULUS_MODELS_MAX_RESIDENT`). A chat model and the completion model therefore no
longer unload each other; otherwise models swap as before. `GetLoaded` names the model used last. This settles the open
question in the completions design above in favour of the recommended option.

**The NPU.** Models laid out for OpenVINO (an artifact with `openvino_model.xml` and the tokenizer files) are run by
`oculus-models-openvino`, a Vala program over OpenVINO GenAI's C interface that answers `/health` and chat completions
like `llama-server`. The C calls it uses are declared in a small header in the repo, so building needs only the runtime
library. Plain `/v1/completions` are not served (the C interface only takes a chat history); completion models run on
llama.cpp. Measured on an Intel AI Boost NPU with Qwen3 INT4 NPU builds: the NPU prefills in fixed 1024-token chunks, so
the first token takes a fixed time for any prompt up to 1024 tokens, then generation is steady.

| Model | First token | Tokens a second | RAM (no VRAM) |
|---|---|---|---|
| Qwen3 8B | about 10 s | about 6 | |
| Qwen3 4B | about 6 s | about 11 | about 4 GiB |
| Qwen3 1.7B | about 2.5 s | about 17 | |

The 4B is the NPU model (`qwen3-4b-npu`); it is for short background jobs, not conversation. The 1.7B fails a plain
prompt-injection check and the 4B is weaker than the 8B on it, so no NPU model may act on what it reads. The mirrored
files are FluidInference's Apache-2.0 NPU build, pinned by checksum, not a conversion of ours; the toolbox's NPU driver
cannot compile them, so NPU work runs on the host.

**Pictures, video and music.** The service speaks to `sd-server` (images, image-to-image through `init_image` and
`strength`, and video through `/oculus/v1/videos/generate`) and `ace-server`. Found with the real servers: `sd-server`
refuses model files linked from outside its model directory, so each model's own store folder is its model directory with
relative links into its `oci` folder; the mirrored FLUX.2 Klein 4B then made a picture in 42 s on the CPU. The mirrored
ACE-Step files are byte-identical to the ones already run through the daemon. Z-Image and Wan 2.2 are mirrored and not yet
run. Atelier makes pictures, pictures from a start picture, and short videos (2, 4 or 6 seconds).

**The mirror.** Each model is an OCI artifact on `ghcr.io/oculus-desktop/models/<id>` (weights as layers named by file
and, for a multi-file model, by slot), signed with a sigstore key and licence-gated every day. Two runs that queue behind
each other used to plan from the commit that started them, which lacked the first run's "Published" records, so the second
published the same models again and failed; the plan job now checks out the newest main. Mirrored and signed: Qwen2.5
Coder 1.5B and 7B, FLUX.2 Klein 4B, Z-Image Turbo, Wan 2.2 TI2V 5B, ACE-Step 1.5 Turbo and Qwen3 4B (NPU).

### Later findings (2026-12-23)

- **Real model checks from the mirror.** Z-Image Turbo, ACE-Step 1.5 Turbo, Wan 2.2 TI2V 5B and Qwen3 4B (NPU) now all run from the mirror's files and are marked verified in the catalog. Wan on the CPU: a 480x288, 9 frame clip with the default 20 steps takes about 3.5 minutes and shows a recognisable paper boat on water, low quality at that size; 8 steps at 320x192 gives colourful mush, so the default step count is not to be lowered.
- **Picture to picture.** On FLUX.2 Klein 4B, a strength of 0.3 to 0.4 keeps the scene and applies the change; from 0.5 up the original is lost. Atelier's default is 0.4.
- **Small models and untrusted text.** Qwen3 4B on the NPU gives good summaries and action items in 7 to 11 seconds but followed an instruction inside an email and said it had forwarded the mail as instructed (it cannot act; the answer is misleading). Its Terminal explanations were sensible. The catalog marks it `small`, and the Ask panel says "(small model)" with a tooltip. The rule stays that no AI path acts on a mailbox; a small model is for plain summaries.
- **Code completions with a real model.** Qwen2.5 Coder 1.5B filled in well when text followed the cursor and ran on at the end of a file with no text after it, so Code now asks for fewer tokens there and keeps only the first block, and sends nothing for an empty file. Real key events (see `oculus-marble/tests/send-keys.py`) showed that Tab never accepted a suggestion in the real editor: GTK does not count a bare Tab as a valid accelerator. Fixed; tests that call the accept function directly could not see it.
- **Closed Ask pane layout.** The Ask panel expands horizontally, and a closed `Gtk.Revealer` around it expanded too, so with AI on a closed pane took a share of the window (Terminal: 659 of 1024 px). Terminal, Lectern and Cellmere are fixed (`hexpand = false` on the revealer, the width on the panel); the Mail patches follow. A test with no model service cannot see it, because with AI off the panel is hidden.
- **Real chats from the mirror.** Qwen3 8B (about 82 tokens a second, 5.8 GiB of video memory), Gemma 4 12B (about 49, 8.3 GiB) and Devstral Small 2 (about 14, with part of the layers offloaded to RAM, 12.8 GiB) all answered through the service on the desktop after installing from ghcr. The fit check compared a model's need with the card's total video memory, so Devstral passed on a busy desktop and then ran out of memory; the catalog now lists higher numbers and the check is being changed to use free memory.

## Cloud sign-in findings

Researched 2026-12-23 from each provider's published terms and developer pages (the pages are mostly undated). The service
builds **API keys only**: a key the person pastes into AI Settings, kept in the keyring and read only by `oculus-models`.
The provider bills the key; it does not draw on a chat subscription.

| Provider | Official programme for third-party desktop apps | Subscription sign-in in third-party apps | Verdict | Built |
|---|---|---|---|---|
| Anthropic (Claude) | None for consumer plans; the Platform OAuth "linked billing" beta bills the customer's API organisation, not a Claude plan | Third parties may not offer Claude.ai login or route requests through Free/Pro/Max credentials; the exception is the person signing in inside the unmodified Claude Code binary | Forbidden | API key |
| Google (Gemini, Antigravity) | Gemini API OAuth is for the developer's own Cloud project (documented for testing), not tied to a Google AI Pro login; no programme found for using Antigravity entitlements | Antigravity's terms forbid using its OAuth tokens or entitlements in third-party tools outside the official runtime; driving the unmodified official harness (ACP, headless CLI) is allowed | Forbidden for token sign-in | API key |
| OpenAI | "Sign in with ChatGPT": open-source apps register as a dynamic agent client (authorization code + PKCE, loopback redirect, no secret) | Allowed through that flow for eligible Plus/Pro users, with plan-usage scopes the person approves; closed-source apps likely need approval | Allowed for open-source apps (governing legal terms not read) | API key; sign-in is a candidate follow-up |
| xAI (Grok) | No public registration programme for third-party apps found; named partners (OpenCode, Kilo Code) are promoted | No terms found that allow or forbid other apps | Unclear | API key |

Not built, and why: Anthropic and Google forbid it; xAI is unclear; OpenAI's flow needs registration and a read of the
governing terms first. Where a provider's terms are unclear the rule stands: API keys only. Notes and sources:
`side-session-notes/cloud-signin-research.md`.

Driving the official CLIs as a child process (Claude Code's headless mode, Antigravity's `agy`) with the person signed in
inside the tool is a separate question from sign-in in our own flow; it is not built (see the CLI research notes: Claude
Code works with caveats, `agy` is a poor fit for plain chat).
