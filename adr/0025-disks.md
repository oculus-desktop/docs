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
- **Use For Games** flags a partition (any non-system volume, on any drive, mounted anywhere) for the game launchers. The flag is the
  filesystem UUID as a file in `/etc/oculus/game-drives.d`, written by `oculus-disks-helper games-drive`. The patched `flatpak run`
  (`oculus-flatpak-game-drives.patch`) adds the flagged partitions' mount points to the sandbox of each launcher listed in
  `/usr/share/oculus/game-launchers.conf` every time it starts, so a launcher that is already open has to be restarted. On filesystems with
  owners the root of the partition is made sticky and world-writable like `/tmp`, so each user's launchers keep to their own folders.
  Deleting, erasing or formatting a volume removes its flag. It replaces the per-folder `AddGamesFolder` grant (ADR 0016).
- **TPM unlock** binds to PCR 7 only, so updates do not break it. It protects a drive that is removed or thrown away.
  It does not protect one stolen with the whole computer: `/boot` and the initramfs are not encrypted or signed.
  Closing that gap needs a signed unified kernel image. Encrypted data volumes are mounted at startup only this way,
  because a key file would sit on an unencrypted system volume.
- **In-place encryption** uses `cryptsetup reencrypt`, which shifts the data in its crash-safe mode. The system volume is done by the
  dracut module `47oculus-encrypt`, on the next boot after the page asked for it, and finished in the running system.
- **Self-encrypting drives** use their hardware encryption by default when formatting with encryption. This relies
  on the drive's firmware, and such a volume cannot be resized.
