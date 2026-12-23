# ADR 0043: Paired computers

## Status
Accepted (2026-12-23). Built and tested in two virtual machines: pairing, SSH, sudo detection, unpair, Open Desktop and
the session service. Not yet packaged or in the image.

## Context
A person with a weaker computer (the deck) wants to use a stronger one (the shed) on their tailnet, for AI work, to
sign in over SSH and to open its desktop, without passwords. [ADR 0021](0021-parental-controls-across-devices.md)
already links a parent's computer to a child's over Tailscale; pairing is the same idea between two accounts of the same
person, and is not specific to AI.

## Decision
- **A pairing links one account on one computer to one account on another**, both on the same Tailscale user, with
  per-link signing and box keys shared with Family (`oculus-link`). The person confirms a six-digit number on both
  screens and their password on each.
- **SSH.** A per-pairing key pair; the peer's key goes into `authorized_keys` restricted to the tailnet addresses, the
  host key is pinned at pairing (no trust on first use). The image's `sshd` answers on the tailnet only by default; the
  Firewall page can open it elsewhere.
- **Sudo.** Pairing never writes sudoers. Over a paired session sudo has no password only if the account already has none
  on that computer; the page says which, and a change to local sudoers changes it at once.
- **Open Desktop.** One button; the signed request from the deck stands in for a password. The shed starts its screen
  sharing server with a one-connection password, shows a notice with Disconnect when someone is using a signed-in
  session, or uses an off-screen desktop when nobody is.
- **For apps.** `com.oculusdesktop.Pairing1` (`Peers`, `Reach`, `OpenChannel`) forwards a named service socket (for
  example the model service) over SSH; sandboxed apps never get a shell. Each Flatpak must be allowed once.
- **Parents.** Two computers of one parent share one parent account on each supervised computer; where two already
  exist they are merged (the older kept, the other's home moved aside for 30 days). Instructions travel as sealed
  envelopes through Family's courier, so a supervised computer that is off reconciles when it is next on, and every Oculus
  computer on the tailnet is a relay.
- **Children.** Pairing is off for child accounts until a parent approves it.
- **Revoking.** Unpair removes keys on this computer at once, even when the other is off, and notifies the peer through
  the relays.

## Consequences
- One shared link library for Family and pairing keeps what is signed identical; Family builds it in as a subproject.
- Opening ports on the tailnet zone (`oculus-pairing` firewalld service) and enabling a user service in the image.
- Open: the merge on real computers, the lock-screen and notification paths on real hardware, packaging.
