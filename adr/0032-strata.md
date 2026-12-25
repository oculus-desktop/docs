# ADR 0032: Strata, snapshots of the home folder

## Status
Accepted.

## Context
Oculus had no Timeshift equivalent. Homes on encrypted disks are btrfs subvolumes (ADR 0028), so snapshots are cheap.

## Decision
`com.oculusdesktop.strata` (`oculus-desktop/oculus-strata`), from Software only, built on ADR 0031.

- The app (Vala, Granite) has no filesystem, system bus, network or host access.
- Two user services with no view of the home: `manager` (serves the app) and `snapshot` (timers).
- One root helper, behind four policies: view and restore (no password), take snapshots (no password), delete
  (password), roll back (password).
- Read-only snapshots in `/var/home/.oculus-store/`, outside the home. Automatic ones are off until turned on, skipped
  when nothing changed, and pruned by count and when the disk is nearly full. Manual ones are never pruned.
- Restore never overwrites: what was there is renamed "(before restore)".
- Rollback runs at the next boot, before `systemd-homed`: the current home is moved aside whole and kept.

## Consequences
- Snapshots are on the same disk: not a backup, and the app says so.
- Only subvolume homes. Nested subvolumes are not captured.
- Rollback also takes back app settings, the keyring and SSH keys.
- Uninstalling removes automatic snapshots and keeps manual ones.

## Amendment: an API for the agent launcher
`oculus-agent` takes a snapshot before an agent runs without asking (ADR 0041), but it runs on the host, and since
ADR 0031's caller check the `manager` service admits only Strata's own app. The app therefore answers
`com.oculusdesktop.strata.Snapshots` on its own bus name (`CreateSnapshot`, `ListDirectory`, `Restore`) and passes each
call to `manager`; D-Bus starts it without a window. Nothing that deletes or rolls back is offered. No host rule changes.
Any unsandboxed program of the person's can make these calls; it could already pass as the app (ADR 0031), and restore
never overwrites. A sandboxed app can only by declaring the name.
