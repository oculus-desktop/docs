# ADR 0004: Modern system primitives

- Status: Accepted

## Decision and rationale
| Component | Why |
|---|---|
| `kmscon` | Modern DRM/KMS console with proper Unicode and font rendering, replacing the legacy kernel VT. |
| `ntsync` | Kernel NT synchronization primitives that improve Wine/Proton performance. Loaded via `modules-load.d`. |
| `systemd-homed` | Self-contained accounts that fit an immutable root. Homes are subvolumes on an encrypted disk and LUKS images otherwise (ADR 0028). Initial Setup falls back to unencrypted storage only after explicit user confirmation. |
| `oo7` | Rust Secret Service implementation for the keyring. On machines with a TPM, `oculus-keyring` encrypts the `login` keyring with a random key sealed to it; otherwise the login password encrypts it. |
| `malcontent` | Parental controls and app filtering integrated with GNOME/Flatpak. |
| `stratis` | Pool-based storage management with snapshots and thin provisioning. |
| `podman` | Rootless containers for development and workloads, the natural complement to an image-based host. |

## Consequences
- The TPM-sealed keyring cannot be password-guessed on another machine. It does not protect against root or the user's own
  programs, which can unseal the key. Clearing the TPM, reinstalling, or moving a home to another computer loses the saved
  passwords. Keyrings other than `login` stay password-based.
- Several of these are young. Each needs smoke tests and a documented fallback.
- Package availability and service names must be verified for each Fedora release (see the TODOs in `os-image`).
- Enabling by default is done through systemd presets, so users can still disable them.
