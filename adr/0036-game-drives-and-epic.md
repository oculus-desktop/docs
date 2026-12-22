# ADR 0036: Game drives are a property of a partition, and the Epic Games Launcher

## Status
Accepted. Replaces the `AddGamesFolder` and `RestartApp` parts of ADR 0016 and the "Allow writing to a folder…" patch of ADR 0015.

## Context
Each game launcher we ship (Lutris, Nexus Launcher, openbnet) carried a patch that asked the settings daemon, through the app bridge, to
let it write to one folder on another drive. The grant was a per-user, per-app, per-folder Flatpak override, a launcher had to restart for it to
apply, and Steam had no such patch at all. A fifth launcher, the Epic Games Launcher, would have been a fifth copy.

## Decision
- **The partition is flagged, not a folder.** In System Settings > Disks every non-system volume on any drive has "Use For Games". The flag is
  the filesystem UUID as a file in `/etc/oculus/game-drives.d`, written by `oculus-disks-helper games-drive` (one administrator
  authentication; ADR 0025). It does not depend on where the partition is mounted, and the partition may be used for anything else too.
- **Permissions are looked up when a launcher starts.** `oculus-flatpak-game-drives.patch` makes `flatpak run` add the mount points of the flagged
  partitions to the sandbox of an app that comes from the Oculus remote and is listed in `/usr/share/oculus/game-launchers.conf`. The
  path inside the sandbox is the real path, so a library path saved in a launcher stays valid. A user's `--nofilesystem=<path>` override still
  wins. Apps carry no drive permission and no patch; a launcher that is already open has to be restarted.
- **Who may write.** On filesystems with owners the root of a flagged partition is `root:root 1777`, like `/tmp`: each user's launchers make
  their own folders and cannot touch another user's. FAT, exFAT and NTFS have no owners; there the mount decides, and the helper does not change it.
- **Never a system volume.** The helper refuses to flag anything that backs `/`, `/var`, `/boot`, the EFI partition, swap or a home folder, and
  `flatpak run` ignores a flag on one. Deleting, erasing or formatting a volume removes its flag.
- **Migration.** `oculus-settings-daemon` finds the folders the old patches had allowed (`filesystems=` lines in a user's override files for the
  listed launchers) that are on a non-system partition and offers, once a week at most, to flag that partition. When the partition is flagged it
  removes the old lines. Until then the old override keeps working. A user who is not an administrator cannot migrate.
- **Epic Games Launcher** is Flathub's package rebuilt on the Oculus runtime (`apps/overlays/com.epicgames.launcher.yml`), like Steam and Lutris.
  Epic's terms do not allow redistribution, so Epic's `.deb` is extra data: the user's machine downloads it and `apply_extra` unpacks it. Games run through
  the `egl-umu` scripts (pinned commit), which here call the shared umu and GE-Proton extensions (ADR 0033) instead of a zipapp and their own
  download. The build fetches the `.deb` only to take its menu icons (not kept in our repository, as in Flathub's package); nothing else of Epic's is in the image.

## Consequences
- Epic's updates reach users with Flathub's, with nobody having reviewed them; a change to Flathub's permissions or to the two modules we
  replace stops the build (contract, ADR 0029) until someone checks the overlay.
- Release order matters: the `oculus-flatpak`, Disks and daemon packages ship first, then the launchers lose their old static permissions.
  Otherwise a user with a second drive that is not flagged yet loses access.
- The launcher needs 64-bit Intel or AMD; Epic publishes no other build.
- Flagging adds a world-writable (sticky) folder at the root of the partition, so anyone using the computer can create folders on it.
