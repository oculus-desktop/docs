# 0046. VR headsets

Status: Proposed (not yet tried with a headset)

## Context

PC VR on Linux with a standalone headset such as the Meta Quest 3S needs a server on the computer that encodes what a
game draws and sends it to an app on the headset. Valve's way (SteamVR with Steam Link) calls its Linux support
experimental, and Flatpak Steam cannot give SteamVR's compositor the `CAP_SYS_NICE` its reprojection needs.

## Decision

**WiVRn is the default.** It is open source, supports the Quest 3S, has its headset app in the Meta Store, and runs
Steam's VR games through xrizer and OpenComposite without SteamVR. SteamVR with Steam Link stays possible and
experimental; no privileges are added for it.

- **The app** (`io.github.wivrn.wivrn` in the Oculus remote) is Flathub's recipe rebuilt on the Oculus runtime, server
  only, without x264 and without permission to run programs on the computer. It adds the headset's battery to the D-Bus
  interface. It is not preinstalled, like Steam (ADR 0013).
- **Steam** reads WiVRn's runtime socket, its OpenXR and OpenVR files and its app folder. The server in turn reads only SteamVR, its lighthouse settings and the room setup from Flatpak Steam's folder, never the account's sign-in.
- **Settings > VR Headset** (`oculus-settings-vr`) is the server's interface: install, on and off, pairing, the paired
  headsets, the connected one, and the switches below. The server runs as a user unit on the games' GPU.
- **USB cable:** a udev rule names the headset's network interface and a NetworkManager profile brings it up, never as
  the default route. No developer mode or adb.
- **Suspend:** the settings daemon keeps the computer awake while a headset is connected.

### The headset's keyboard, mouse and game controller

Opening `/dev/uinput` allows making any input device, so WiVRn does not get it. A system service of the app
(ADR 0031), only for someone at the computer and approved when the app is installed, makes exactly three devices and
passes their descriptors over D-Bus. The `uinput` bus in App Services is offered to this app alone. The approval decides
who may type and point; it does not limit what an approved virtual keyboard types.

### SteamVR controllers and trackers

`--device=all` would be the only stock way to give WiVRn the dongles' hidraw nodes, and it also gives everything else.
Our patched Flatpak adds `--hidraw=CLASS`: the app gets the `/dev/hidraw*` nodes that a udev rule of the OS marks
`OCULUS_HIDRAW=CLASS`, looked up when it starts. `vr` lists the hardware of `steam-devices`' SteamVR rules, without the
Steam Controller's receiver. `flatpak override --nohidraw=vr` takes it away. Because a running sandbox gets no new
nodes, plugging a dongle in restarts the server, after a connected headset has left.

Apps asking for `--hidraw` must be built with the patched Flatpak, so the job that builds apps with host services runs
it, and the patched package has to be published before such an app is built.

## Consequences

- WiVRn is installed for everyone, and installing it needs an administrator (a parent on supervised computers).
- The headset app comes from the Meta Store and updates by itself; the two versions have to match exactly, so the
  rebuild has to follow WiVRn releases quickly.
- Community documentation says SteamVR tracked devices do not work with Flathub's WiVRn. Our build enables the feature
  and grants the devices and SteamVR's folder, but whether that is enough is only known once tried with the hardware.

## Owed before "Accepted"

Pairing from the Store app; Wi-Fi and USB streaming; image quality and latency on NVIDIA and AMD; an OpenVR and an
OpenXR game from Steam; audio, microphone and controllers; no suspend during play; tracked devices and their
calibration; the headset's keyboard, mouse, game controller and rumble. Until then nothing public says Quest headsets
are supported.
