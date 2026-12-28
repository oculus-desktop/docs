# ADR 0057: Granite 9 is the default, and specs live with their source

## Status
Accepted (2026-12-28).

## Context
`oculus-granite` was Granite 7, with Granite 9 and 6 as suffixed packages, and the repository's `main` was not the
branch we packaged. Most of our software is moving to Granite 9. An audit of our specs against the Fedora packaging
guidelines also found that our own specs, kept in `packages`, drifted from the code they describe.

## Decision
- **Granite 9 is `oculus-granite`**, built from `main`. Granite 7 and 6 are compat packages, `oculus-granite7` and
  `oculus-granite6`, built from `granite-7` and `granite-6`. Sonames and `pkg-config` names do not change.
- **A green commit on any of the three branches releases that Granite**, tagged in its own series (`9.0.0-N`, `7.9.0-N`,
  `6.3.0-N`).
- **The spec of an Oculus-owned package lives in its repository.** `packages` pins the tag, and writes the release
  (`%autorelease`) and changelog (`%autochangelog`) from the repository's history when it builds. Such a spec takes no
  patches and no build-time edits: the source is changed instead.

## Consequences
- The other components move the same way, one build lane at a time, and are brought up to the guidelines as they move.
- Software still on Granite 7 is ported to Granite 9; Granite 7 then leaves the OS image and stays in the Flatpak runtime.
- A release number no longer equals the number of the tag it was built from.
