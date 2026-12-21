# ADR 0010: Developer platform

- Status: Accepted

## Context
Oculus Desktop should be a good development machine on first login. The host is immutable (bootc) and host package installs
are blocked by policy, so tooling has to ship in the image, come from per-user toolchain managers, or run in containers.
Omarchy was the reference: it ships `mise` and installs languages on request (`omarchy-install-dev-env`); it has no local HTTPS
or Docker-compatible rootless container story, so those parts are designed here.

## Decision
- **Packages (tier 1, Fedora):** git, git-lfs, gh, git-delta, difftastic, git-credential-oo7, gcr, mkcert, nss-tools, podman-docker,
  podman-compose, everyday CLI tools (ripgrep, fd, bat, eza, fzf, zoxide, tmux, direnv, yq, btop, just), FIDO/smartcard support
  (libfido2, pcsc-lite, yubikey-manager), android-tools and the cloud CLIs awscli2 and azure-cli. AWS's `session-manager-plugin`
  (needed for `aws ssm start-session`; not in Fedora) is AWS's own RPM in tier 2, at a pinned version and checksum. `rootfs/etc/gitconfig` sets helpers only: oo7 credential helper (stores tokens), Git Credential Manager for
  `dev.azure.com` (in place of oo7 there; its tokens are kept in the keyring too), delta pager, `git dft` for difftastic.
  No identity or branch policy.
- **Git Credential Manager (Oculus RPM):** not in Fedora; `oculus-desktop/packages` repacks upstream's release build and
  follows new releases by itself. `git-credential-azure`, used before, always signed in at Microsoft's shared endpoint, so
  Azure DevOps rejected its token where the organization's tenant was not the account's own, and it could not refresh one.
- **mise (Oculus layer):** installed from the `jdxcode/mise` COPR in tier 2. Tier 2 is rebuilt on every CI run (ADR 0008), so
  each daily build takes the newest mise without pinning. The repo file is removed in the same `RUN`.
- **Missing commands forward to mise:** `/etc/profile.d/oculus-mise.sh` defines a `command_not_found` handler (bash and zsh,
  interactive shells only) that runs `mise x <tool>` directly for the ~35 commands in `/usr/share/oculus/mise-tools.list`
  (node, npm, python, pip, dotnet, java, mvn, gradle, go, cargo, ruby, ...). A real installed tool always wins. A project's
  `mise.toml`, `.tool-versions` or `global.json` picks the version, otherwise `@latest`. Disable with `OCULUS_NO_MISE_FALLBACK=1`.
- **SSH agent and signing without repeated prompts:** `gcr-ssh-agent` (user socket; `SSH_AUTH_SOCK` is exported by `oculus-session-env.service`, because `environment.d` cannot expand `${XDG_RUNTIME_DIR}`). Passphrases
  are stored through libsecret in the oo7 keyring, which is unlocked at login: by a TPM-sealed key (`oculus-keyring`), or by `pam_oo7` on machines without a TPM. gcr stores a passphrase only when the
  prompt's "remember" choice is ticked, so `oculus-pantheon-agent-polkit` (which implements `org.gnome.keyring.SystemPrompter`)
  shows that choice, ticked by default. `ssh-keygen -Y sign` (git SSH signing) uses the agent. If this fails in practice the
  fallback is an oo7-native agent.
- **Local HTTPS:** one mkcert CA per machine, created by root at boot (`oculus-mkcert-ca.service`, only while none exists) and
  trusted system-wide, so GNOME Web, .NET, Node, Java and curl trust it with no environment variables and **no prompt**. Existing
  users get it on the first boot after updating. `CAROOT=/var/lib/oculus/mkcert` (via `environment.d`); the key is readable by
  group `wheel`, so administrators run `mkcert api.localhost` directly. `oculus-mkcert-user.service` trusts the CA in each user's
  NSS database and pre-creates `~/.local/share/mkcert/localhost+wildcard.pem`. `*.localhost` resolves through `myhostname`;
  `net.ipv4.ip_unprivileged_port_start=80` lets rootless containers and dev servers use 80/443.
- **Rootless podman as Docker:** user `podman.socket` is enabled by preset; `DOCKER_HOST` and
  `TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE` point at it; `podman-docker` provides `docker`, `podman-compose` provides compose.
- **Virtual machines (QEMU/KVM, no libvirt):** the full `qemu-system-x86` set (not `-core`), `qemu-img`, `swtpm`, `passt`, OVMF, virtiofsd,
  `qemu-system-aarch64-core` + `edk2-aarch64` and `qemu-user-static-aarch64` (binfmt, so `podman run --platform linux/arm64` works).
  `/dev/kvm` is already world-accessible (Fedora's udev default); `vhost_net` and `vhost_vsock` load at boot. `oculus-vm`
  (`create`, `run`, `list`, `delete`, `doctor`; also `oculus-dev vm`) runs rootless x86_64 guests with UEFI (optional Secure Boot),
  TPM 2.0, virtio disk/net/GPU, PipeWire audio, SSH port forward and virtiofs shared folders; aarch64 guests run emulated. No
  daemon and no root. libvirt and virt-manager were left out to keep the immutable host free of a root daemon and firewall/dnsmasq config.
- **Developer helpers:** `oculus-dev doctor|setup|up|down|route|proxy`, Quadlet templates for postgres, redis, mailpit and minio,
  a Caddy proxy for `https://<name>.localhost`, dev sysctls (inotify, `vm.max_map_count`) and `NOFILE`, udev rules for adb and
  USB serial, and a build-tools package set installed into the first Toolbox.

## Consequences
- The local CA is trusted for all domains by every user of the machine and its key is readable by `wheel`. This matches mkcert's
  usual model; wheel members are administrators already. `oculus-mkcert-ca --rotate` regenerates it.
- Tools mise has installed are on the session PATH (`oculus-session-env` appends `~/.local/share/mise/shims`), so IDEs and scripts run them by
  name. The install-on-first-use fallback works in interactive shells only; elsewhere an uninstalled tool is a plain "command not found".
- Azure Repos credentials are kept per organization (GCM reads it from the path, hence `credential.useHttpPath`).
  `oculus-dev azure <org> <account>` picks the account ahead of the first sign-in, and replaces the URL rewrites that
  earlier releases wrote.
- Passphrase-protected SSH keys prompt once per key (with "remember" ticked) and then never again, across reboots.
- The image gets larger by the dev packages (tier 1) and mise (tier 2, small).
