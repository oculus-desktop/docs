# 0011: Oculus Machines drives the host's QEMU, not libvirt

Status: accepted (2026-12-06)

## Context
Oculus Machines (`com.oculusdesktop.machines`) is a Granite VM manager shipped as a Flatpak. ADR 0010 left
libvirt out of the image on purpose (no root daemon, no firewall or dnsmasq setup). The image already ships
`qemu-system-x86`, `swtpm`, `virtiofsd`, `passt` and `edk2-ovmf`, and `oculus-vm` runs them rootless.

## Decision
- The Flatpak bundles no virtualization stack. It writes the argv of QEMU, swtpm and virtiofsd into
  `<machine dir>/run/*.args` and starts them on the host with `flatpak-spawn --host oculus-machines-run`.
- `oculus-machines-run` (os-image) only accepts directories under `~/.local/share/oculus/machines` and only
  runs `qemu-system-*`, `swtpm`, `dbus-daemon` and `virtiofsd`. It does not filter QEMU's own arguments, so this narrows the
  sandbox escape rather than removing it.
- The machines directory is mounted at the same path in the sandbox (`--filesystem=xdg-data/oculus/machines:create`).
- Display and clipboard use QEMU's D-Bus display on a private per-VM `dbus-daemon` (the wrapper supervises it; Libmks 0.1.5 needs a bus connection, not p2p) and `qemu-vdagent` (guest runs spice-vdagent); spice-gtk is GTK3 only. The image needs `qemu-ui-dbus`.

## Consequences
- libvirt stays out of the image; ADR 0010 is unchanged.
- QEMU, virglrenderer and OVMF follow the OS image; VMs survive closing the app.
- The Flatpak only works on Oculus hosts and holds `--talk-name=org.freedesktop.Flatpak`.
