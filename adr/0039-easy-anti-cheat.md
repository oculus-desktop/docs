# ADR 0039: Easy Anti-Cheat, for Fortnite and other protected games

## Status
Accepted. Builds on ADR 0014 (Secure Boot keys), 0031 (app services) and 0036 (Epic Games Launcher).

## Context
Fortnite and other Epic games use Easy Anti-Cheat (EAC) for Linux. EAC's setup guide asks for two things from the computer: its helper service, installed
as root, and, on Fedora, the kernel arguments `lockdown=integrity iommu.passthrough=0 intel_iommu=on sysctl.kernel.kexec_load_disabled=1`, with
Secure Boot, TPM 2.0 and IOMMU turned on in the firmware. Epic's installer is one binary that is also the service. It installs itself for every game
(`install standalone`), and on a read-only `/usr` it builds a systemd-sysext. Games reach it over an abstract socket, which needs no filesystem
permission from a sandbox that shares the network. The service updates itself afterwards.

## Decision
- **The service ships with the Epic Games Launcher**, as an app service (ADR 0031), so installing Epic installs it, with the same approval: an
  administrator, or a parent for a supervised child. The policy and its helper (a shell script) are files of our overlay (`service_overlay: true`),
  reviewed like a third party's (`reviewed_services`).
- **Epic's installer is extra data**, downloaded to the computer, never stored by us. Its sha256 is in the signed policy, and the helper refuses any other file.
- **App services grew three generic grants** instead of an image command made for EAC: `Sysext=`, `Owns=` and `{app.extra}` (ADR 0031 amendment).
- **The kernel arguments are the user's choice.** `oculus-game-protection` sets them with `bootc loader-entries set-options-for-source` under its own source
  name, so turning them off removes exactly these. The Epic wrapper asks the settings daemon (`GameProtection` on the app bridge, listed launchers only)
  when they are missing, and the daemon shows the question on the host. A switch in System Settings > Security & Privacy > Game Protection turns them off, and shows
  whether Secure Boot, a TPM and IOMMU are present, since we can't turn those on.
- **Keys**: nothing new. EAC accepts Universal Blue's Secure Boot key (ADR 0014).

## Consequences
- Epic changes the installer at an unversioned URL. A fresh install then fails to download until the pin is bumped and reviewed; a weekly check opens an issue. An
  installed service keeps itself current.
- Epic's service runs as root and is a binary we can't read. Its install is reviewed once, as an administrator-level app service.
- With `lockdown=integrity`: hibernation is blocked (nothing in our settings offers it, but a dconf value could ask for it), unsigned kernel modules are
  refused (ours are signed with Universal Blue's key), and MSR, `/dev/mem` and ACPI table overrides stop working.
- Epic's program insists on uid 0 and calls `systemctl` and `systemd-sysext` itself. The action therefore has `RootUser=yes` (uid 0 of its own sandbox, with
  only the capabilities listed, among them CAP_SETUID and CAP_SETGID, so the policy is administrator-level), and the helper puts stand-ins for the two commands
  first in PATH. The host then labels the image's files by their paths (`setfiles`), merges it and restarts its socket.
- **Each person is let in when they start the launcher.** The wrapper asks the settings daemon (`RunLaunchAction` on the app bridge, listed launchers only), which asks
  the app services to run the app's `OnLaunch=` action for that person. The app services accept this only from the settings daemon's own program, only for `Auth=yes` policies that
  are not kept, and the action only adds the caller's own user number. A person added after the install is therefore admitted at their first launch.
- Tested in an enforcing VM (`oculus-app-services/tests/vm/eac.sh`, Epic's real setup program): install on approval, merged system extension, socket
  active, a player admitted, a game-style connection starting the service, a second install, and uninstall. Not tested: a real Fortnite launch, EAC's full check
  on real hardware with TPM 2.0, the sandbox of Epic's Flatpak reaching the socket from umu.
