# ADR 0017: Tunnel bridge for AWS SSM database tunnels

- Status: Proposed

## Context
Sequeler (SQL client) connects to databases directly or through an SSH tunnel. Many teams reach their databases through AWS Systems Manager (SSM): an EC2 instance in the VPC forwards a port, and nobody keeps an SSH key or opens port 22. That is `aws ssm start-session --document-name AWS-StartPortForwardingSessionToRemoteHost`, which needs the AWS CLI, the Session Manager plugin, and the user's profiles and SSO tokens in `~/.aws`.

The Flatpak cannot do this itself without giving the sandbox the user's cloud credentials (`--filesystem=~/.aws`) and a copy of the CLI, and a copy would not see the profiles' SSO cache or the host's login flow. The usual shortcut, `--talk-name=org.freedesktop.Flatpak` and `flatpak-spawn --host aws ...`, is a full sandbox escape. ADR 0016 rejected it for Lutris, and the same reasoning applies.

## Decision
- **The AWS CLI and the Session Manager plugin are part of the host image** (`os-image`, ADR 0010): `awscli2` and `azure-cli` from Fedora, and `session-manager-plugin` as AWS's own RPM at a pinned version and checksum (it is not in Fedora and AWS publishes no repo). Azure has no Sequeler feature; the CLI is there for people who work with Azure.
- **A bridge** (ADR 0016), `com.oculusdesktop.TunnelBridge`, in `oculus-settings-daemon` next to the app bridge. Same rules: its own bus name, the caller's app ID is read from its sandbox (`CallerInfo`), and the allowed callers are in `/usr/share/oculus/tunnel-bridge.conf` (initially Sequeler).
  - `ListAwsProfiles()`: profile names from `~/.aws/config` and `~/.aws/credentials`. Names only, never keys or tokens.
  - `OpenSsmTunnel(profile, region, target, remote_host, remote_port)` returns `(handle, local_port)` once the plugin reports "Waiting for connections". The profile must be one of the listed ones; the region is `""` or looks like `eu-west-1`; the target is `i-...` or `mi-...`; the host is a DNS name or IPv4 address; the port is 1 to 65535. Nothing else is taken from the caller: no document name, no extra CLI option, no environment, no working directory, no executable.
  - `Close(handle)` ends a tunnel the same caller opened; `Closed(handle, reason)` is sent to the caller alone when one ends. A caller that leaves the bus loses its tunnels. At most 8 tunnels per app.
- **No shell.** The command is an argument vector: `setsid aws ssm start-session --target T --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters <JSON> --profile P [--region R]`. `setsid` makes the CLI the leader of a process group of its own, so ending a tunnel signals the CLI and the plugin it started together (TERM, then KILL after 5 seconds).
- **The local port is chosen by the bridge**, free on `127.0.0.1` at that moment, and handed back; the app no longer needs a fixed port.
- **Expired SSO logins** are reported with the CLI's own message. The bridge does not run `aws sso login`; the user does, in Terminal. A later method could open the browser flow.
- **Sequeler** gets a downstream patch (`flatpak-remote/apps/patches/io.github.ellie_commons.sequeler/`): a tunnel type on its SSH tunnel tab, with AWS profile, region and instance fields, and a build permission `--talk-name=com.oculusdesktop.TunnelBridge`. It gets no `~/.aws`, no Flatpak portal, and no network access it does not already have. The local forwarded port is reachable by every process of the user on that machine, as any SSH tunnel's would be.

## Consequences
- The sandbox never sees the user's AWS credentials or the `aws` command; a compromised Sequeler can ask for tunnels to instances the user's profiles can reach, and nothing else.
- The user's AWS profiles and SSO session are used as they are on the host: the same login serves Terminal and Sequeler.
- Without the bridge (another distribution, or an older Oculus), the patched Sequeler shows the AWS option as unavailable.
- Another allowed app is a change to the policy file in the image.
- The bridge is host code that runs a program from the caller's words; the validation tests and the end-to-end script stay with it.

## Verification
Unit tests (`oculus-settings-daemon`: `tunnel-bridge`) cover the policy, every validator (options, JSON break-outs and newlines are refused), profile parsing (names only), the command built, the free port and the error summary.

`tools/tunnel-bridge-e2e.sh` runs on a private D-Bus session and a headless mutter, with installed Flatpak apps as the sandboxed callers and a fake `aws` and `~/.aws`. Checked: a host caller, an app without the bus name and an app outside the policy are refused; profiles are listed by name and no key is returned; the CLI is given exactly the instance, document, parameters, profile and region; the tunnel runs while the caller is there and is gone, with its child, after `Close` and after the caller leaves; a handle that is not the caller's is refused; an unknown profile, an option as the profile, a region or host that carries an option or breaks out of the parameters, a bad instance and port 0 are refused with nothing started; an expired login's message comes back.

Not verified: a real AWS account and the real Session Manager plugin (no AWS access was available); Sequeler itself with the patch (ADR work in `flatpak-remote`); the `session-manager-plugin` RPM install in a built image.
