# ADR 0042: AI tools, the model switcher and cloud providers

## Status
Accepted (2026-12-23). Built: the tool layer in Marble, Stamp's and Mail's migration (not yet merged), the switcher and
the provider layer. Not built: the other packs, the migration of Quill, Cellmere, Lectern, Terminal, Web and Code, and
account sign-in for providers.

## Context
[ADR 0041](0041-local-ai-and-agents.md) said a model only suggests and gets no tools from mail or web text. People want
more: a model that finds a message, drafts a reply and adds an event, with the safeguards of a person pressing Send. They
also want to pick the model, on this computer, on a paired computer or from a provider (Claude, Gemini, GPT, Grok).

## Decision
- **Every action a model can cause is a Marble tool.** A tool has a name, argument schema, a **tier** and the
  **permissions** it needs. Marble ships packs for what many apps need (document, mail, calendar and tasks, page,
  terminal, files, create, settings); an app may register its own tools, only through the Marble API. An app contains no
  code that reacts to a model's output outside a registered tool; a lint (`check-no-app-actions`) in each app's tests
  fails on a use of the removed API or a tool without tier and permissions. The old `AskPanel.accepted` stays,
  deprecated, until every app has moved.
- **Tiers, decided by the platform.** Read runs on its own and is logged. Draft produces something inert that a person
  accepts. Act asks every time and can be undone. Send, forward, delete for good, unsubscribe, purchases and running a
  command are never tools: the pack only opens the place a person does it (the composer, a confirmation) and a real
  click or key press finishes it.
- **Outside text is data.** Text from messages, pages and terminal output taints the turn: no "Always Allow", a card
  shows where a request came from, a new recipient or calendar is flagged, and a reply goes only to the message's sender.
  Every call is logged to Activity. Models that cannot call tools (the NPU helper, small models) get read-only packs or
  none. AI off, or Family's lock, removes tools with the rest of AI.
- **The model switcher** lists installed models grouped by where they run (this computer, a paired computer, a
  provider), with GPU, NPU, Small and Cloud tags. The service owns each app's chosen model, its cloud policy (Ask each
  time or Never) and what the person agreed to, so Flatpak apps and AI Settings see the same policy. Anything outside this
  computer needs a first-use sheet that says what leaves it.
- **Cloud providers** (Anthropic, OpenAI, Google Gemini, xAI) are adapters in `oculus-models`, translated to the
  OpenAI-shaped API apps already use. Keys are kept in the keyring, read only by the service, never by apps, never logged
  or put in error text. A request flagged private (private browser windows, encrypted mail) is refused for any provider;
  a child account has providers off until a parent allows the `cloud` feature. Account sign-in is built only where the
  provider's terms clearly allow it; for now Claude signs in through the unmodified command-line tool. No app is locked
  out of cloud by policy: a person's choice per app is Ask each time or Never.

## Consequences
- A new capability is a tool declaration, so it gets the same tiers, permission, logging and tests everywhere.
- Marble grows (tool code, cards, picker, consent sheet) and has to be released ahead of the apps that use it.
- Keys are as safe as the login keyring; a same-user native process can read it, and the sandbox protects the Flatpaks.
- Open: the other packs, the migrations, account sign-in for Google, OpenAI and xAI, and the terms of each provider.
