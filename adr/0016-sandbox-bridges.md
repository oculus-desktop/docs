# ADR 0016: Sandbox bridges for Flatpak apps

- Status: Proposed

## Context
Some apps want to start things outside their sandbox: Lutris runs `flatpak-spawn --host flatpak ...` to list and start Flatpak games, and wants "Run in terminal". Flathub's usual answer is `--talk-name=org.freedesktop.Flatpak`, which is a full sandbox escape: the app can run any command on the host. The other way round, giving an app the bus name of a host app is no better. A well-known name on the session bus exposes every method of every interface on it, and Oculus Terminal's `GApplication` has `--execute`, so `--talk-name=com.oculusdesktop.terminal` would let an app run any command too.

## Decision
- **A bridge is a separate bus name**, owned by a service that offers a few fixed methods. Apps get the bridge's name and never the name of a host app or of `org.freedesktop.Flatpak`.
- **The service finds out who is calling.** It asks the bus for the caller's process ID and reads `/proc/<pid>/root/.flatpak-info`, as xdg-desktop-portal does. The caller's process is the app's own xdg-dbus-proxy, which runs in the app's sandbox root, so the app cannot choose the answer. Callers that are not Flatpak apps are refused. The same small helper (`CallerInfo`) is in both services.
- **No Flatpak option crosses a bridge.** The services run `flatpak run` themselves, without a shell, and never forward `--command`, `--filesystem`, `--device`, `--talk-name`, `--env`, `--socket`, `--share` or `--cwd`, nor an environment or working directory. Otherwise the caller could hand itself or the target more access than it has.
- **Terminal bridge** (`com.oculusdesktop.terminal.Launcher`, in Oculus Terminal, D-Bus-activatable): `RunInApp(argv)` opens a tab that runs `flatpak run --command=<argv0> <caller's own app ID> <rest>`. The program runs in the caller's own sandbox, so the bridge adds no access; the tab says so. The caller never names an app or a host program. Limits: 256 arguments, 64 KiB, 8 open tabs per app. `Exited(handle, status)` is sent to the caller.
- **App bridge** (`com.oculusdesktop.AppBridge`, in `oculus-settings-daemon`): `ListApps`, `Run(app_id, {arch, branch, installation}, args)` with `Exited`, `SteamAccount`, `Install`, `AddGamesFolder` and `RestartApp`.
  - Only callers named in `/usr/share/oculus/app-bridge.conf` may use it; initially Lutris.
  - An app can be started only if it is installed and either its exported desktop entry has `Categories=Game` or the policy lists it as a launcher (Steam, Heroic). `ListApps` shows only those.
  - `Run` takes three plain words (checked) and the target's own arguments, which follow the app ID, so Flatpak never reads them as options. Any other key is refused. At most 16 running apps per caller.
  - `SteamAccount` returns the SteamID64 and name of the account used last, from `loginusers.vdf`; no token and no other Steam file.
  - `Install` opens Software (`appstream://<id>`); the user decides. There is no uninstall.
  - `AddGamesFolder` (callers in the policy's own `[GamesFolders]` list, separate from `[Callers]`: Lutris, Nexus Launcher, openbnet; being listed there does not let an app start others) lets a game launcher write to a folder on a second drive, which its sandbox shares read-only (`--filesystem=/var/mnt:ro`). **The caller names no path.** The daemon shows the folder chooser itself (the desktop portal's, from the daemon, so the path is a real host path), and the user's choice is what allows it. It then refuses anything that is not strictly inside `/var/mnt`, `/run/media` or `/media` once symlinks are resolved (so not the roots, the home folder or system folders) and any name Flatpak's `--filesystem` syntax would misread (`;`, `:`, control characters, backslash). It adds `filesystems=<folder>` to the **caller's own** override file, so the grant shows in Settings > Applications and `flatpak override --user --nofilesystem=<folder> <app>` takes it back. One dialog at a time per app.
  - `RestartApp(args)` (same list): a sandbox's mounts are fixed when it starts, so a newly allowed folder is writable only after a restart. The caller quits after the call; once its bus connection is gone (30 seconds at most) the daemon runs `flatpak run <the caller's own app ID> <args>`. It can restart only the caller, with up to 8 plain arguments (1 KiB) that do not start with `-`, so it cannot carry a Flatpak option or start another app. Lutris uses it with an install URL and reopens the installation where it was (patch 0005 of ADR 0015); everything created inside an allowed folder afterwards needs no further restart.
- **Steam games stay on the portal path**: apps start them with `xdg-open steam://...`, which the OpenURI portal hands to the Steam Flatpak.

- **Tunnel bridge** (`com.oculusdesktop.TunnelBridge`, in `oculus-settings-daemon`): opens AWS SSM port-forwarding tunnels with the host's AWS profiles for Sequeler. See ADR 0017.

## Consequences
- Apps that have nothing to do with a bridge cannot see it; apps that want one get a short, fixed list of things they can do instead of the host.
- Lutris needs two small shims (`pantheon-terminal` and `oculus-flatpak`) and a downstream patch for `lutris/util/flatpak.py` (ADR 0015); Flathub's `--filesystem=<dir>` and `--command=` for other Flatpaks are not honoured.
- A game's Flatpak runs as a child of the settings daemon, not of the caller, so the caller cannot see its processes in `/proc`.
- The policy file is part of the image; adding an allowed app is a change to it.
- Every bridge is code that must keep refusing the dangerous cases; the tests below stay with it.

## Verification
Unit tests (`oculus-terminal`: Launcher Test; `oculus-settings-daemon`: app-bridge) cover validation, the commands built, caller-ID parsing, the policy, game/launcher selection and the Steam account parser.

End-to-end scripts (`oculus-terminal/tools/launcher-e2e.sh`, `oculus-settings-daemon/tools/app-bridge-e2e.sh`) run on a private D-Bus session and a headless mutter, with an installed Flatpak app as the sandboxed caller. Checked: a host caller is refused; an app without the bus name cannot reach the service; a program ran inside the caller's sandbox and its exit status came back; Flatpak options in the caller's words stay arguments; `--command`, `--filesystem` and an option hidden in a branch are refused; a non-game app is refused and nothing is started by a refusal.

Not verified: Lutris itself (the shims and patch are in ADR 0015's work); Wine and GameMode inside the second sandbox instance that "Run in terminal" starts; the `xdg-dbus-proxy` path on a real session with Lutris's own proxy; the policy file's installation path on an installed image.
