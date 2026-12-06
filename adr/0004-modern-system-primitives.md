# ADR 0004: Modern system primitives

- Status: Accepted

## Decision and rationale
| Component | Why |
|---|---|
| `kmscon` | Modern DRM/KMS console with proper Unicode and font rendering, replacing the legacy kernel VT. |
| `ntsync` | Kernel NT synchronization primitives that improve Wine/Proton performance. Loaded via `modules-load.d`. |
| `systemd-homed` | Portable, encrypted, self-contained home directories that fit an immutable root. Initial Setup falls back to unencrypted storage only after explicit user confirmation. |
| `oo7` | Rust Secret Service implementation for the keyring, with TPM-backed storage options. |
| `malcontent` | Parental controls and app filtering integrated with GNOME/Flatpak. |
| `stratis` | Pool-based storage management with snapshots and thin provisioning. |
| `podman` | Rootless containers for development and workloads, the natural complement to an image-based host. |

## Consequences
- Several of these are young. Each needs smoke tests and a documented fallback.
- Package availability and service names must be verified for each Fedora release (see the TODOs in `os-image`).
- Enabling by default is done through systemd presets, so users can still disable them.
