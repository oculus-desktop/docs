# ADR 0021: Parental controls across devices

- Status: Proposed

## Decision
A parent manages a child's computer from their own over Tailscale. The service is `oculus-family` (`oculus-familyd` as
root, `oculus-family-agent` in each session); Screen Time & Limits is its front end.

- Devices are linked by Tailscale identity, then talk with per-link keys. The parent gets a "remote administrator"
  account on the child's computer, refused at its login and lock screens.
- The daemon enforces what `malcontent` only records: time limits, app blocks and software installs.
- Requests from a child are sealed and can be carried by any Oculus computer on the tailnet, or by a relay container,
  when parent and child are not on at the same time.
- A supervised account may install and restart into system updates (`bootc upgrade`) without asking; rollback still asks.
- Website blocking uses maintained block lists through `malcontent`, in host and Oculus runtime apps.
- A parent can see a supervised screen (view-only, announced) or open a desktop of their own that nobody at the computer
  sees. Both run `gnome-remote-desktop-daemon --oculus-assist` with a password made for one connection.

## Rationale
| Alternative | Why not |
|---|---|
| A hosted parental-control service | Needs accounts and a server we would run; the tailnet already identifies devices. |
| Tailscale Services for discovery | Needs tagged devices, which lose the user identity linking relies on. |
| `gnome-remote-desktop` headless mode for the parent's desktop | No monitor until a client connects, so the Dock was not drawn, and it stores a password. |
| RDP with the remote administrator's password, for any client | RDP's network authentication needs the password or its NT hash on the server. We keep neither. |

## Consequences
- Downstream patches in `gnome-remote-desktop`, `malcontent`, Epiphany, Gala and the greeter have to be carried.
- "View Screen" and "Open Desktop" work from the Oculus settings page only.
- Someone who can boot other media, or has root, can get around all of it. A child with a terminal can hide the web
  filter from a Flatpak app.
- Limits apply while the computers are apart; changing them needs the child's computer online.
