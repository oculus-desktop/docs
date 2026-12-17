# ADR 0014: NVIDIA modules from Universal Blue's akmods, no Oculus signing key

- Status: Accepted (supersedes the module build and signing parts of ADR 0006)

## Context
Epic's Easy Anti-Cheat on Linux refuses custom-signed kernel modules, which is what Oculus shipped: NVIDIA's open modules
built with DKMS in CI and signed with an Oculus key that users enrolled in the firmware (MOK). EAC does recognise the
modules Universal Blue publishes (`ghcr.io/ublue-os/akmods-nvidia-open`), built for the stock Fedora kernel and signed with
their key (`CN=ublue kernel`).

## Decision
- The image uses Universal Blue's prebuilt kmod **and** the matching userspace RPMs from the same image. No NVIDIA repo and no compile step remain in the build (the
  one thing Universal Blue's image lacks, the `nvidia-driver-selinux` policy package, is taken from negativo17 at build time, as ublue does); `ci-select.sh` pins the akmods image by digest.
- The image kernel is the one those modules were built for (`pin-kernel.sh` reads it from the kmod RPM, fetching it from
  Koji when Fedora no longer carries it). While their akmods trail Fedora's newest kernel, the image trails too and a
  `kernel-holdback` issue is opened.
- The Oculus module-signing key and CI secret (`MODULE_SIGNING_KEY`) are retired. The Universal Blue public certificate
  is vendored as `nvidia/akmods-ublue.der`; the build checks that the modules are signed by it.
- Enrollment (`oculus-nvidia-mok`) now imports the Universal Blue key with their published password. On machines that
  enrolled the old Oculus key, the same service queues its deletion (the old public certificate stays in the image under
  `/usr/share/oculus/secureboot/legacy/` for that purpose) together with the new key, so one restart covers both.
  MokManager always asks for confirmation of a deletion at the next boot; that cannot be skipped.
- `oculus-nvidia-gate` recognises the `ublue kernel` key.
- The gaming hardware modules (ADR 0013) come from the same publisher (`ghcr.io/ublue-os/akmods`, tagged by kernel, pinned by digest) and are signed with the same key. Because the enrollment is no longer only about NVIDIA, `oculus-nvidia-mok` keeps its name but lists why approval is needed.

## Consequences
- EAC games work with the NVIDIA modules; Oculus no longer holds a signing key that could be lost or leaked.
- The driver version follows Universal Blue's cadence, not NVIDIA's own release; the Flatpak GL extension for the driver
  version may lag (`oculus-flatpak-extensions`).
- We depend on a third party's CI and signing key; if they stop publishing, the image stops updating NVIDIA until
  another source is chosen.
- The legacy certificate can be removed from the image once users have had a few releases to move over.
