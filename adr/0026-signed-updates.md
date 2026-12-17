# ADR 0026: Installed systems verify the OS image

- Status: Proposed

## Context
CI signs `os-image` with keyless cosign, but installed systems accepted any image. `containers-policy.json` can check a
keyless certificate only by email address, and a GitHub Actions identity is a workflow URL with none
([container-libs#625](https://github.com/podman-container-tools/container-libs/pull/625) would add it).

## Decision
- CI adds a second signature with our own key pair, in cosign 2.x's format (containers cannot read 3.x bundles).
  Keyless signing stays for people who verify by hand.
- A build gets the tags users follow (`latest`, the release stream) only after it is signed and verified.
- The image ships `/etc/containers/policy.json`: `default: reject`, `ghcr.io/oculus-desktop/os-image` only with a
  signature from the primary or the backup key, everything else as open as before.
- The installer passes `--enforce-container-sigpolicy`. The policy is applied even without it, so systems already
  installed and the QCOW2 image need no migration and no flag.

## Rollout
1. Add the secrets `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD` to `os-image`, commit both public keys, and publish at
   least one build signed with them.
2. Only then release the policy. The image build fails while a public key is missing, and publishing fails if the
   policy is there but the secret is not.

## Consequences
- A signing mistake stops installed systems updating, and no update can fix it. Recovery, as root: in
  `/etc/containers/policy.json`, set the `ghcr.io/oculus-desktop/os-image` entry to
  `[{"type": "insecureAcceptAnything"}]`, run `bootc upgrade`, then restore the file.
- Unsigned images are refused, including `:dev` dry runs and builds older than step 1.
- A stolen CI secret can sign images. Rotate by signing with the backup key and shipping new public keys.
- Move to keyless verification once Fedora's containers can match a workflow identity.

## Verification
`os-image/tests/test-signature-policy.sh` checks the shipped policy against a local registry: both keys accepted,
unsigned and foreign signatures refused, other repositories unaffected.

In a VM installed without the flag (origin `ostree-unverified-registry`), with the policy pointed at a local registry
and throwaway keys: after upgrading to a build carrying the policy, `bootc switch` and `bootc upgrade` refused an
unsigned image and left the system unchanged, a signed one applied, rollback worked, and `podman pull` still worked.
Not yet verified: a fresh install through the installer, and the real `ghcr.io` signatures made by CI.
