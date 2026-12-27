# ADR 0052: AI Inbox in Mail

## Status
Accepted.

## Context
A week of mail holds tasks and news that are easy to miss. The models of ADR 0039 run on this computer, but a week of
mail does not fit in one prompt of even the largest installed one.

## Decision
- **Opt-in.** Nothing is read before the person turns the AI Inbox on, and it follows the AI setting of ADR 0039.
- **Inside Mail.** Mail already runs in the background, so there is no second daemon. It updates hourly; on battery only
  while the page is on screen.
- **The best model installed** (not a small one), through Marble's `find_best_chat_model`.
- **Screen first.** A week can hold thousands of messages. The model sorts conversations by sender and subject, and only
  those that may matter are read, at most 150 new ones a run; answered and flagged ones always count. The topics still
  see the subjects of the rest.
- **The week's mail is saved** in the background, up to 20 messages to a request and two requests at a time per account. While the page is on screen a run
  waits 30 seconds at most for mail, then works with what is saved, says that not everything was reviewed, and is made
  again sooner once more has arrived.
- **Two passes.** Notes on each conversation, several to a request and cached until the conversation changes, then one
  combining pass for to-dos and one for topics. Replies are held to a JSON schema (`ask_json`). The model cites note
  numbers only; the app maps them to messages and drops what does not fit.
- **Mail is untrusted text.** These requests carry no tools (ADR 0041), and the output is only displayed.
- **State in SQLite**, readable by the person's account only. Encrypted mail is never summarised into it.
- **Ratings** are stored locally; the app picks the ones closest to this week's mail (FTS5) and puts them in the prompt as
  examples. No fine-tuning. A tool the model calls was not used: a reply cannot be held to a schema and use tools at
  once in llama.cpp.
- **A finished task** is kept out until its messages are more than 7 days old.

## Consequences
- The first run can take minutes and uses the GPU; later runs read only what changed.
- Mail builds Camel's IMAP provider from the Platform's Evolution Data Server release, with a bulk fetch added, and
  loads it in place of the Platform's: a server such as Gmail delays each command by seconds, and Camel fetches one
  body per command. The pinned release must follow the Platform's when that is updated.
- A request behind a dull subject can be missed.
- Quality depends on the installed model, and the page says it can be wrong.
