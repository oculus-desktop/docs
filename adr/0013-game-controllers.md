# ADR 0013: Game controller support

- Status: Accepted

## Context
Oculus Desktop should make game controllers work without setup, in Steam (Flatpak or native) and in other SDL/evdev games, with the Nintendo Switch Pro Controller as the first-class case. Steam is not preinstalled; if a user installs it, controllers must just work.

Baseline checked on the host (2026-12-06, kernel 7.3.7-300.fc45, bluez 5.88, steam-devices 1.0.0.101, SDL3 3.4.22, libmanette 0.2.13):

- `hid_nintendo`, `hid_playstation`, `hid_microsoft`, `uinput`, `uhid` and `joydev` modules exist; `hid_nintendo` is loaded. There is no `xpad` module.
- `steam-devices` (`60-steam-input.rules`) already grants `uaccess` on hidraw for the Pro Controller (057e:2009, USB and Bluetooth) and Joy-Cons (057e:2006/2007), and on `/dev/uinput`. `/dev/uhid` is root-only; Steam does not need it.
- `/etc/bluetooth/input.conf` has only commented defaults. bluez 5.88 defaults `UserspaceHID` to true; `ClassicBondedOnly` only affects controllers that do not bond.
- `joycond` is not in the Fedora repositories and is not installed.
- Verified on hardware (Switch Pro Controller over Bluetooth, 2026-12-06): pairing and reconnect by button press, battery (UPower `GAMING_INPUT`), rumble and live input in the Game Controllers panel. Gyro through Steam Input is not verified, and neither are the daemon's connect and low-battery notifications or the idle inhibit.

## Decision
- **Rely on the kernel drivers and `steam-devices`** for the Pro Controller and other mainstream pads. No new udev rules or Bluetooth drop-in until a real failure shows they are needed.
- **Do not preinstall Steam.** Controller access must work after the user installs it.
- **Defer `joycond`.** Its rules (`72-joycond.rules`, `89-joycond.rules`) tag Nintendo event nodes `MODE=0600`, strip `uaccess` and ACLs from the Pro Controller's hidraw nodes, and expose a virtual pad instead, whether or not the service runs. That takes the Pro Controller away from Steam Input (gyro, rumble, native mapping). Joy-Con pairing is the only benefit, and we have no Joy-Con hardware. If it is added later, it must ship with the Pro Controller (2009) lines removed from its rules, and be verified against Steam.
- **UI** (shipped in 27.0): a Game Controllers panel in Settings (`oculus-settings-gamepad`, Hardware category) with a live diagram, battery and rumble test; pairing hints and a link to it in Bluetooth settings; connect and low-battery notifications and an idle inhibitor while a controller is in use, both in `oculus-settings-daemon`.

## Consequences
- Only the Switch Pro Controller over Bluetooth is verified on hardware. Joy-Con, DualSense, DualShock 4, Xbox and 8BitDo rely on upstream drivers and `steam-devices`, and are marked unverified until someone with the hardware tests them.
- Xbox pads over the wireless adapter and over Bluetooth use `xone` and `xpadneo` (see below); without the Secure Boot approval, Bluetooth pads stay on `hid-microsoft` and do not prompt.
- Open checks on the real image: reconnect by pressing a button after sleep, battery in the Power indicator (UPower `GAMING_INPUT`), rumble, and gyro through Steam Input with `hid_nintendo` loaded.

## Update: out-of-tree drivers (2026-12)

- The image installs Universal Blue's prebuilt `xone`, `xpadneo`, `openrazer` and `v4l2loopback` modules for the same kernel as NVIDIA's (ADR 0014, `os-image/drivers/install.sh`). `wl` is left out because its package disables the built-in Broadcom drivers.
- Narrower than upstream's packaging: `mt76x2u` stays enabled (only the Xbox adapter's IDs are moved to `xone`), OpenRazer drives keyboards and mice only (headsets and accessories stay with OpenRGB), and `xpadneo`'s rules act only when its module has loaded.
- The adapter's firmware is Microsoft's and is not in the image: Game Controllers settings offers to download it, under Microsoft's terms, to `/var/lib/oculus/firmware`.
- Secure Boot approval is asked for only when such hardware is present; the virtual camera has its own notice in Sharing.
- `xone` stopped active upstream maintenance in July 2026. If it stops building for a new kernel, drop it rather than hold the kernel back.
- The virtual camera is loaded by `oculus-virtual-camera.service`, not `modules-load.d`: without the Secure Boot approval the latter leaves `systemd-modules-load` failed.
- Checked in a Secure Boot VM: no prompt without matching hardware, the modules are refused before approval and load after it, and the virtual camera carried a test feed. Unverified on hardware: Xbox pads and adapter, Razer keyboards and mice.
