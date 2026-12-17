# 25. Managing disks in System Settings

Date: 2026-12-16

## Status

Accepted.

## Context

The installed system had no way to manage storage: neither GNOME Disks nor GParted is in the image.

## Decision

`oculus-settings-disks`, an original Switchboard page, talks to UDisks2 and systemd-homed. A small helper run through
`pkexec` does what neither offers: TPM enrolment, in-place encryption and self-encrypting (TCG Opal) drives. It also does the jobs that would otherwise take several
UDisks calls, such as deleting a volume that has startup entries, so that each asks for a password once; it checks
again that the system is not using the device.

- **Protected volumes.** Anything backing `/`, `/var`, `/boot`, the EFI partition, swap or a home folder is never
  unmounted, formatted or deleted. It can be resized when that works while mounted.
- **Mount at startup** is an `fstab` line by UUID under `/var/mnt`, with `nofail`.
  Game launchers see `/var/mnt` read-only and a drive mounted later appears in them without a restart; a folder on it becomes writable for a launcher only when the user allows it from the launcher's install-location page (ADR 0016, `AddGamesFolder`).
- **TPM unlock** binds to PCR 7 only, so updates do not break it. It protects a drive that is removed or thrown away.
  It does not protect one stolen with the whole computer: `/boot` and the initramfs are not encrypted or signed.
  Closing that gap needs a signed unified kernel image. Encrypted data volumes are mounted at startup only this way,
  because a key file would sit on an unencrypted system volume.
- **In-place encryption** uses `cryptsetup reencrypt`, which shifts the data in its crash-safe mode. The system volume is done by the
  dracut module `47oculus-encrypt`, on the next boot after the page asked for it, and finished in the running system.
- **Self-encrypting drives** use their hardware encryption by default when formatting with encryption. This relies
  on the drive's firmware, and such a volume cannot be resized.
