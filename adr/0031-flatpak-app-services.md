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
- Root actions are declared commands or the app's own helpers, run in a transient unit with only the listed
  capabilities and writable paths. Parameters are typed and filled by the executor.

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
`[Policy x]` (`Description`, translatable as `Description[de]`, `Auth`, `Actions`), `[Action x]` (`Command` or `Helper`+`Arguments`, `Capabilities`,
`Write`, `HostMounts`, `As`, `When`). `oculus-app-services/tests/example-policy.ini` uses all of it.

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
