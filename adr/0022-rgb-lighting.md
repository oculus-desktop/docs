# ADR 0022: RGB lighting control

- Status: Proposed

## Decision
RGB lighting is built in. OpenRGB 1.1 drives the hardware (our `openrgb` package), run by `oculus-openrgb.service` as
an unprivileged user on a private Unix socket. `oculus-lightingd` (`com.oculusdesktop.Lighting1`), its only client,
remembers what each device shows and renders our effects. The front ends are a System Settings page and the Lighting
app, a Flatpak whose only permission beyond a window is talking to that service.

- Raw device access goes to the server's group, not to the signed-in user, so no desktop app can write to SMBus.
- Motherboard, memory and graphics card lighting is looked for by default; Settings can turn it off.
- A device is not written to until the user changes it.
- Music effects: a per-user service reads the monitor of the default output, never a microphone unless the user picks
  one, and sends only the loudness of sixteen bands. The user can choose another output's monitor, audio tunnelled from
  another computer or an input (`AudioSource`, API 3); the service lists what can be heard from what the listener finds.
- The only OpenRGB changes we carry are the socket, the i2c switch, four Lenovo keyboard IDs and leaving out an Acer
  mode its protocol notes warn against.

## Rationale
| Alternative | Why not |
|---|---|
| Fedora's OpenRGB 1.0~rc2 | Its server allows [local and remote root](https://security.opensuse.org/2026/08/25/openrgb-remote-vulnerabilities.html). |
| Upstream's systemd unit | Runs as root and listens on TCP. |
| Shipping OpenRGB's window | Not a HIG app, and it wants raw hardware access for the user. |
| Device access through `uaccess` | Every program of the signed-in user could write to SMBus. |
| An out-of-tree kernel driver for WMI-only laptops | We have no module signing key (ADR 0014). |

## Consequences
- OpenRGB detection runs on every machine. OpenRGB warns that some hardware has been damaged by it in the past.
- Laptops whose lights are only reachable through firmware (for example the Acer Nitro ANV16-41) are not supported
  until the kernel has a driver.
- The app and the image update separately, so `com.oculusdesktop.Lighting1` only gains members.
- Settings belong to the computer, not to a user, and effects also run at the login screen.

## The app is not preinstalled

The Lighting app is not in the default app set. The System Settings page installs it from the Oculus remote with one click.
