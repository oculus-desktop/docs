# ADR 0034: The OS image build verifies the packages

- Status: Accepted (amends ADR 0002, which left RPM signing as future work)

## Context
Every Oculus component (gala, the greeter, wingpanel, the keyring, the polkit agent, the afterimage helper and the rest)
reaches the OS image as an RPM from the `pantheon-repo` OCI image on GHCR, mounted at build time with `gpgcheck=0`. The
finished image is signed (ADR 0026), but nothing checked what went into it: a tampered `pantheon-repo` would have been
signed as the OS.

## Decision
- CI signs every RPM and the repodata with one GPG key (RSA 4096, signing subkey) before the repo image is built
  (`packages/scripts/sign-repo.sh`). The signing happens on the copy that is published, so RPMs carried over from earlier
  builds are signed too, and the build cache stays unsigned.
- The private key is kept like the app and service keys: the whole key, a revocation certificate and the passphrase in
  `OneDrive/Oculus/rpm-signing-key/`, and only the signing subkey and passphrase in CI (`RPM_SIGNING_KEY`,
  `RPM_SIGNING_PASSPHRASE` of `oculus-desktop/packages`).
- The public key is committed in `packages/signing/`, in `os-image` (`rootfs/usr/share/oculus/keys/oculus-packages.gpg`)
  and shipped by `oculus-release` (`/etc/pki/rpm-gpg/RPM-GPG-KEY-oculus-desktop`).
- The image build reads the key from its own checkout, never from the repo it verifies, and installs with `gpgcheck=1`
  and `repo_gpgcheck=1` (`os-image/ci/write-pantheon-repo.sh`). `PANTHEON_REPO_GPGCHECK=0` exists for local tests with an
  unsigned repo and is never set by CI.

## Rollout
1. Create the key, store it, set the secrets, commit the public keys (done together).
2. Publish a fully signed `pantheon-repo`.
3. Only then merge the image build that requires signatures. The image build fails while the repo is unsigned.

## Consequences
- A signing mistake stops image builds, not installed systems. Recovery: fix the signing step, or build with
  `PANTHEON_REPO_GPGCHECK=0` on a machine you trust.
- A stolen CI secret can sign packages. Rotate by adding the new public key next to the old one (`gpgkey=` takes both),
  signing with the new key, then dropping the old one. The revocation certificate is in the OneDrive folder.
- Third-party repositories used at build time (the mise COPR, Tailscale) already verify their own keys.
