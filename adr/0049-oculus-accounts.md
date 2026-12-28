# ADR 0049: Oculus Desktop accounts in Online Accounts, with a token of its own for every app

## Status
Accepted. Tried against the real authorization server in a VM on 2026-12-26.

## Context
People should sign in to their Oculus Desktop account once. Apps then ask GNOME Online Accounts' D-Bus API for a token.
Online Accounts hands every caller the same stored token, so any app that may talk to it gets everything the account can do.

## Decision
- **Our own repository, `oculus-online-accounts`**, from GNOME 3.58.1, replaces Fedora's `gnome-online-accounts` (it provides and
  obsoletes it). Providers cannot be added from outside the library. New code is Vala; a C file we have to change is
  ported to Vala first, as `goaprovider.c` was. The rest is to be ported later.
- **The `oculus` provider** signs in with OAuth 2.0 (PKCE, a public client) in an embedded web view, and binds its refresh
  token to a key of its own with DPoP.
- **An app never gets that token.** `GetAccessToken` exchanges it for one for the caller (RFC 8693).
- **The system says who the caller is**, never the caller: a sandboxed app by the `.flatpak-info` of its D-Bus
  connection's process; a program of the immutable image by its desktop file in `/usr/share/applications` and that file's
  `X-Oculus-ClientId`. Anything else is refused.
- **Approval is the server's.** When it asks for the person's consent, Online Accounts shows its page in a window and the
  call waits.

## Consequences
- Each GNOME release has to be merged by hand, and changes to `goaprovider.c` carried into the Vala port. The image build
  fails when Fedora's `gnome-online-accounts` is newer than the release ours is from.
- Passkeys are unlikely to work in the embedded view.
- Callers must raise the D-Bus timeout for the first call.
- Host programs are trusted because the image ships them.
- The per-app rule does not hold against an app that can read the login keyring, where the refresh token and device key are.
- A Flatpak allowed to talk to Online Accounts can still ask for other providers' tokens, as before.
- An exchanged token is a plain bearer token (no `cnf`), so the app can use it. Its `aud` and `client_id` are the app's
  client, and `act` names Online Accounts.
- The client needs the `offline_access` scope; without it sign-in fails with `invalid_scope`.
