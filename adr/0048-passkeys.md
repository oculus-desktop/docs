# ADR 0048: Passkeys: the Credential portal, with our own service behind it

## Status
Proposed.

## Context
Sites that offer passkeys do not work in Oculus Web: WebKitGTK has no WebAuthn (WebKit bug 205350). Passkeys can live in three
places, and all three are wanted: this computer, a USB security key, and a phone. Oculus Web is a Flatpak, so whatever holds
the keys has to be on the host and reachable from a sandbox.

The XDG desktop project has an experimental Credential portal (flatpak/xdg-desktop-portal#1889) with credentialsd behind it.
On 2026-12-25 no xdg-desktop-portal release, Fedora 45 or Rawhide carried it.

## Decision
- **The XDG Credential portal** is what browsers call. We carry it as a patch on a rebuild of Fedora 45's xdg-desktop-portal
  (`packages/specs/oculus-xdg-desktop-portal`), which follows Fedora by itself.
- **The service behind it is ours, in Vala** (`oculus-keyring`, `oculus-passkeys`), in place of credentialsd: it takes the two
  calls the portal makes, checks that the caller is the portal and the app is a browser we trust (`com.oculusdesktop.web`),
  checks that the page's origin may ask for the site, and shows Granite dialogs attached to the browser's window.
- **Keys on this computer are TPM keys.** A root helper (`oculus-passkey.socket`) makes and uses them, and signs only after
  PolicyKit has asked for the password or PIN, never cached, with the site named. Each key's authorization comes from a root-only
  secret, the user and the site. The login keyring holds the record; the keyring manager lists and deletes it and never
  copies it. Passkeys are not synced or backed up, and nothing is attested.
- **Security keys and phones use libwebauthn**, a Rust library with no C interface, through a small one of ours
  (`oculus-keyring/webauthn`). It and the crates Fedora lacks are `oculus-rust-*` packages.
- **Oculus Web gives pages the API** with a script that only converts between the page's objects and WebAuthn's JSON. The web
  process extension reads the origin itself, in a script world the page cannot reach, and requires a secure main frame and a
  user gesture. The browser sends the request only for the page in front of the person, one at a time. Without the portal the
  API is not defined, and sites fall back to passwords.

## Consequences
- The portal is experimental. If upstream changes how it hands requests over, our service has to follow.
- **To drop when upstream catches up:** our xdg-desktop-portal rebuild and its drop-in, once Fedora ships the Credential portal;
  the flag saying this computer can verify the user stays ours until upstream reports it.
- Our origin checks and the built-in authenticator are security-sensitive.
- Reinstalling or clearing the TPM loses this computer's passkeys, so a site account needs another way in.
- Programs running as the user can read which sites have passkeys and delete them. One that has stolen the password or PIN can
  approve a sign-in on this computer, and root can use the keys. None can copy a key elsewhere.
- Phones need Bluetooth.
- Not in the first version: passkeys in frames of other origins (payment forms), and suggestions in a sign-in field.
