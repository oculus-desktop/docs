# ADR 0008: Stable image layers (tiered build)

- Status: Accepted

## Context
The image is published as an OCI image and users update with `bootc upgrade`, which downloads every layer whose digest
changed. Building the whole image from `fedora-bootc` on a fresh CI runner meant almost no layer was reproducible: each
`dnf` `RUN` rewrites the shared rpmdb, timestamps differed, and the initramfs was regenerated. Measured between two
consecutive builds, 81% of the layers (3.6 GB of 4.5 GB) changed, so a one-line Oculus change cost a multi-GB update and a
13 minute build.

## Decision
Layer by how often the inputs change, with Fedora at the bottom and Oculus on top.

- **Tier 1, `os-image-base`** (published image): the kernel pin, RPM Fusion/codecs, every Fedora package the image uses
  (including the Fedora dependency closure of the Oculus RPMs), NVIDIA userspace and the Universal Blue kmod. It is rebuilt only
  when its fingerprint changes (fedora-bootc digest, the tier-1 part of the `Containerfile`, kernel, NVIDIA driver and
  the digest of the Universal Blue akmods image) or when `dnf upgrade --assumeno` against the published tier shows Fedora has updates. An unrecognised
  `dnf` answer fails the job instead of counting as "unchanged".
- **Flatpak seed, `os-image-flatpak-seed`**: a sibling of the Oculus layers, built from tier 1, holding only
  `/usr/lib/oculus/flatpak-seed`. It has its own fingerprint (preinstall list and the apps' OCI digests) and refreshes
  independently.
- **Oculus layers** (the final image `FROM` tier 1): the `oculus-*` RPMs, `rootfs/`, config, initramfs, and a `COPY` of the
  seed.
- **NVIDIA kmod**: no longer built or cached by Oculus; it is Universal Blue's prebuilt akmods image, pinned by digest
  (ADR 0014). An unchanged digest keeps tier 1 unchanged.
- **Deterministic layers:** `--timestamp 1` and `dracut --reproducible`, so identical inputs give identical layer digests.
- **Rechunk tier 1 only** (`rpm-ostree compose build-chunked-oci`, following the previous tier as the layer plan), when it
  rebuilds. A Fedora update then re-ships only the packages that changed rather than whole `dnf` layers.

## Alternatives considered
- **Rechunk the final image too.** Measured: 23% of the image (0.85 GB) for an Oculus-only change instead of 3%, plus about
  10 more minutes per build. Everything that is not an RPM (the seed, the initramfs, `rootfs/`) is grouped into one layer, so
  any overlay change rewrote the 758 MB seed and initramfs with it.
- **Build-cache based reuse (`--cache-from`)** only helps the build, not the size of an update, and is brittle across
  runners.

## Consequences
- An Oculus-only change measured 3 of 141 layers, 0.13 GB of 4.16 GB, in about 4 minutes (it was 81% and about 13 minutes).
  A change that dracut includes in the initramfs still re-ships that layer (about 350 MB).
- Tier 1 and the seed are extra published packages that need pruning, and a tier rebuild takes about 12 minutes (rechunk).
  Rollback is `force_rebuild`, or pinning `FEDORA_TIER` to an earlier `os-image-base@sha256:...`.
- The first upgrade after the switch re-downloads the whole image once, because no old layer matches.
- Dry runs (`workflow_dispatch`, `publish=false`) push `:dev` and print the layer diff, so the effect of any change on
  update size is measurable before it ships. Details are in `ci/README.md` of the os-image repo.
