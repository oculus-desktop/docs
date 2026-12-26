# ADR 0031: Services that a Flatpak ships

## Status
Accepted.

## Context
Some apps need work done outside their sandbox: Strata needs btrfs snapshots, which need root. Putting each app's
service in the OS image ties it to image releases and puts it on every computer. Flatpak has no way to ship a service.

## Decision
An Oculus extension, in three places.

**The app ships data and programs**, never units, D-Bus policy or polkit XML:
`/app/share/oculus-service/{policy.ini,files.sha256,files.sig}` and the programs the policy names.

**A generic host component** (`oculus-app-services`, in the image) verifies the signature and hashes, copies the files
out of the app, and generates everything from fixed templates: user or system services (persistent, D-Bus, socket or
timer activated), one polkit action per policy, and the D-Bus filtering between them.

- The app reaches only its own services (`com.oculusdesktop.Services.<app-id>.<service>`) and, for timers,
  `com.oculusdesktop.AppSchedules`. Services reach only the executor and the names their policy lists.
- Actions are commands the image offers or the app's own helpers, run in a transient unit with only the listed
  capabilities and folders (see the 2026-12-20 containment amendment). Parameters are typed and filled by the
  executor.

**Only the Oculus remote.** A policy is honoured only for an app deployed from the remote named `oculus` at
`oci+https://flatpakrepo.oculusdesktop.com`, and signed with the Oculus service key. `flatpak-remote` signs only apps
marked `host_service`: Oculus's own apps and third parties' direct submissions, not AppCenter rebuilds.
A third party's policy and service programs are reviewed, and signed only while they match the hash recorded then
(`reviewed_services`); a change waits for review.

**Only through Software.** Sideload does not install such an app from a file or link, from any remote: it recognises
one by the names its sandbox asks for (or the access listed in the catalog) and offers to open Software.

**Installed for everyone only.** An app with services can't be installed for one person, whatever it asks for, so
every version goes through one record that the system service holds. What runs as the person is still allowed by each
person for themselves.

**Approval is for what is installed.** The patched Flatpak asks before deploying; a version that asks for more than was
approved is not deployed, and the old one stays.

| Access | Approved by |
|---|---|
| Personal (user services, `As=caller` actions) | that user; their parent if supervised |
| Machine (any root action or system service) | an administrator; a parent on supervised computers |

Software shows the access, worked out from the signed policy, and labels an app that runs its own program as
administrator. A supervised account's request carries the same list to the parent, and the parent's yes is recorded
for exactly that list's digest.

The record only shrinks to what is installed. The system service takes what a newer, narrower version dropped off it
before it answers the deploy question or records an approval, so a wider version can't slip in behind a narrower one.

For a held update, Software and the parent's window mark the lines that are new or ask for more. When an app is
removed, the system service says so to each person's agent, which stops what is left of it and drops the schedules
they had changed.

A personal approval belongs to one account. Anyone else on the computer sees **Allow…** on the app's page in
Software, and the app's services don't start for them until they do.

### policy.ini
`[Manifest] App=` (must be the app's own ID), `[Service x]` (`Type`, `Activation`, `Exec`, `Home`, `Network`, `Talk`,
`SystemTalk`, `Policies`, and `ScheduleAuth` for a system service on a timer), `[Timer x.y]` (`OnCalendar`, `Cron`, `AfterStart`, `Persistent`, `Enabled`, `UserEditable`),
`[Policy x]` (`Name` and `Description`, both translatable, `Capabilities`, `Persist`, `Auth`, `Actions`), `[Action x]`
(`Command` or `Helper`+`Arguments`, `Capabilities`, `Write`, `Read`, `Then`, `HostMounts`, `As`, `When`). `oculus-app-services/tests/example-policy.ini` uses all of it.

## Consequences
- A signed helper with `CAP_SYS_ADMIN` or host mounts is effectively root. The limits reduce accidents; they do not
  contain hostile code. The signing key is as sensitive as the image's.
- Third parties may ship services, and each change to their policy or programs costs a review. The review must also
  find programs that run code outside the signed files; nothing enforces that.
- An app with any machine access has to be installed for everyone.
- Apps using it work only on Oculus Desktop.

## Amendment (2026-12-20): contained actions and host steps
A signed root helper could reach systemd and have an unrestricted unit started for it, so what was approved did not
bound what it did. Actions now run in an SELinux domain that can't control systemd, use the system bus or write system
configuration, and without `HostMounts` also can't see the D-Bus sockets or make new namespaces.

So that contained apps can still do their work, an action can declare steps the host performs: `Stops=`/`Starts=`
(units an image package offers), `Extensions=` (the app's own Flatpak extensions) and `Mount=` (folders a person
chooses). Each is a grant: adding or changing one needs a new approval. The first user is Android apps (ADR 0030).

## Amendment (2026-12-20): nothing beyond the declared capabilities and policies
An adversarial review found ways for a signed app, or a local process, to get more than had been approved. The rule
now is that a service holds only what its policy declares and the person was shown.

**Helpers are confined.** An action runs as an account of its app's own, never as root, inside an empty root that holds
`/usr`, a few files of `/etc`, the app's verified copy and the folders it listed. It has exactly the listed
capabilities. A system service with `Capabilities=` is held the same way. A `HostMounts=` action can't have a root of
its own and gets the other restrictions only. What insists on root (`waydroid init`) is a `Then=` command that the
image ships and the host runs.

**The image says what may be asked for.** `Command=` and `Then=` name commands in `commands.d`; `Write=` and `Read=`
reach only `{store}`, `{caller.home}` and paths in `writable.d` or `readable.d`; `Talk=` and `SystemTalk=` only names in
`talk.d`, never another app's services. Each entry can be limited to one app. All are under
`/usr/share/oculus-app-services/`.

**A policy is a named grant.** `Name=`, `Description=` and `Capabilities=` are shown at the password prompt, with our
own words for each capability. `CAP_SYS_ADMIN`, `CAP_SETUID`, `CAP_SETGID` or `HostMounts=` always need an
administrator's password: on every run, or once with `Persist=yes`, which the prompt says in so many words. A service
on a timer or always running must persist such a grant, and never prompts. Persistent grants are listed and removed in
System Settings, Security & Privacy, App Access. Any new device ID asks again.

**Consent is checked where it matters.** A person's services start only while their own approval covers the version
that is running. Sharing a folder asks for that person's password, naming the folder, and hidden folders are refused.
`Active=yes` refuses a request from a remote login. Callers are identified by their whole cgroup path.

**An app and its services reach only each other.** The patched Flatpak gives an app only its own service names,
whatever its metadata or an override says. Each service's proxy asks the host (`Admits`) about every peer it doesn't
talk to before passing on a call, and passes only the service's own app, installed for everyone; a user service also
only from its own user. So a service need not check who calls it. The patched `xdg-dbus-proxy` does this (`--ask`).

**Accounts go with the app.** Its accounts and groups are removed when it is uninstalled. Its files stay, owned by
root.

**Known limits.**
- A grant with one of the administrator capabilities is as good as root; the confinement only reduces accidents.
- Which app a process is comes from the `/.flatpak-info` in its root. A sandboxed app can't change its own, but any
  unsandboxed process can make one up (with `bwrap`), so it can pass as any app: as you, to your services; as any
  local user with a shell, to system services. Polkit, approvals and the services' own checks still apply.
- An app with the whole session bus (`--socket=session-bus`) can start unsandboxed processes, so it is one of those.
  Its bus is not filtered; the services refuse it like any other app unless it does that.
- A helper can't use `openat2`, which `RestrictSUIDSGID=` blocks.

## Amendment (2026-12-22): system extensions, owned folders and the app's extra data
An app that has to put software on the computer for everyone (Epic's Easy Anti-Cheat service, ADR 0039) had no way to, short of an image-provided
command written for it. Three generic additions, each part of the access an administrator, or a parent, approves, and shown in Software, Security &
Privacy and the parent's window:
- `Sysext=<name>` on an action: its program may make `/var/lib/extensions/<name>.raw`; the host checks that nothing else in that folder changed, makes
  the image root's, and runs `systemd-sysext refresh`. The app gets no systemctl.
- `Owns=/var/lib/<name>`: a folder only this app writes, kept when the app is removed unless its uninstall action removes it.
- `{app.extra}`: the installed app's extra data, read-only, as a path for `Read=` and `Arguments=`, so an action can use what the app downloaded. The
  action must check what it reads against a hash in the signed policy.
- `RootUser=yes` on an action: it runs as uid 0 of its own sandbox, not as the app's account, with only its listed capabilities. `/root` is the person's folder of the store.
- `When=install`: the host runs the action as root each time a version is put in place; an app with only install and uninstall actions needs no service.
- With `Sysext=` the host also labels the image's files by their paths, restarts the sockets named for the extension after merging, and stops them before it is removed.
- `OnLaunch=yes` on an action of an `Auth=yes` policy: the settings daemon, and only it, runs it for the person starting a game launcher (`RunLaunchAction`).

## Amendment (2026-12-26): identifying callers and confirming the user
An app that answers other apps (a password manager) has to know which one is asking, and to know it is the person at the computer. A sandbox lets it do
neither. Two features, declared in `[Manifest]` (`IdentifyCallers=yes`, `VerifyUser=yes`), with or without services. Nothing of any particular app is in
the image.
- Both are personal grants: each person allows them as part of approving the app (a supervised account needs a parent), is shown them in Software and in
  a parent's request, and can take them back without a password (Software, Security & Privacy). A parent or administrator can turn one off for an account
  in Parental Controls, and the person cannot turn it back on.
- The app talks to `com.oculusdesktop.AppFeatures` itself (signing allows `talk`, only with one of the two declared): a name of the same daemon
  with `IdentifyCaller` and `VerifyUser` and nothing else. Flatpak keeps giving no sandbox `com.oculusdesktop.AppServices`, so no patch changes.
- `IdentifyCaller` takes a pidfd and names an installed app of the system installation by its sandbox, or a program of the read-only image by its path,
  never a shell or an interpreter. Anything else is nobody.
- `VerifyUser` checks one generic action, `com.oculusdesktop.appservices.verify-user` (`auth_self`, never kept), with a message naming the app.
- `oculus-app-access provides` lists `feature identify-callers` and `feature verify-user`, so signing and the pre-upgrade check hold apps against releases.

The limit above applies: a program the person runs outside a sandbox can start an installed app with arguments of its own, and so act as that app.
