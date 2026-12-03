# ADR 0001: Use fedora-bootc with composefs as the base

- Status: Accepted

## Context
We want an atomic, reproducible desktop OS with minimal drift. Options: a traditional DNF-based spin, OSTree-only tooling (rpm-ostree and Fedora Atomic style composes), or bootc image mode.

## Decision
Build on `quay.io/fedora/fedora-bootc` and ship the OS as an OCI image. Use the `composefs` backend for a verifiable, read-only root.

## Rationale
- **OCI-native.** The same registries, signing (cosign), layering and CI used for containers apply to the OS.
- **Declarative.** A `Containerfile` is the full definition. Anyone can reproduce or fork it.
- **Official and maintained.** `fedora-bootc` is a Fedora-supported base, unlike a bespoke compose pipeline.
- **composefs** gives content-addressed, integrity-checkable roots and a path to fs-verity and sealed images.
- Versus a DNF spin: no per-machine drift and trivial rollback. Versus OSTree-only tooling: a standard container build workflow instead of a separate compose toolchain.

## Consequences
- Users change the OS by switching images, not installing RPMs on the host. Apps come from Flatpak and containers.
- We need an installer wrapper (`bootc-image-builder`) to get onto bare metal.
- Image size and update cadence become our responsibility.
