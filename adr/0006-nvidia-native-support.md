# ADR 0006: Native NVIDIA support in the image

- Status: Accepted; the module source and signing key were replaced by ADR 0014

## Context
NVIDIA GPUs need NVIDIA's own kernel modules and userspace for acceleration, Wayland and power management. The image is
immutable (`/usr` read-only, host package changes denied), so a runtime driver manager (the old System Settings "Drivers"
tab, backed by `ubuntu-drivers`) cannot work and was removed.

## Decision
- **One image, driver built in.** (Source superseded by ADR 0014: Universal Blue akmods, not NVIDIA's repo.) NVIDIA's **official** Fedora repo is the source (build-time only). NVIDIA lags new Fedora
  releases, so the build uses the newest `fedora<N>` repo that carries the driver (currently `fedora44` on Fedora 45).
- **Open kernel modules** (Turing and newer), built with DKMS in a build stage against the single pinned image kernel and
  packaged as `oculus-nvidia-kmod`, which provides `nvidia-kmod` so the userspace RPMs install without a toolchain.
  Older GPUs keep nouveau (`oculus-nvidia-gate`).
- **Secure Boot:** CI signs the modules with a project key; the public certificate ships in the image. Enrollment is state
  driven (`oculus-nvidia-mok-check.service`, every boot and on NVIDIA GPU hotplug), so fresh installs, upgrades from a
  pre-NVIDIA image and later hardware changes all reach the same prompt. Until enrolled, nouveau drives the display. MokManager needs a password, so Oculus uses a fixed, public one (`oculusdesktop`, as Universal Blue does): it only proves someone is at the keyboard during boot. On a fresh install the key is queued automatically and first-run setup tells the user what to do at the restart; on an existing system, System Settings shows the same steps.
- **Kernel compatibility gate.** The nightly build picks the newest NVIDIA driver, then the newest kernel the modules build
  against, pins it (`KERNEL_VERSION`), and holds back (with a `kernel-holdback` issue) when the newest kernel does not
  work. If none works, nothing is published. The live installer ISO boots the same kernel, copied from the image.
- **Hybrid graphics:** the integrated GPU renders by default; `switcheroo-control` exposes the discrete GPU for apps that
  ask for it (`PrefersNonDefaultGPU`, "Launch using Discrete Graphics Card"); runtime PM (`NVreg_DynamicPowerManagement`,
  udev rules) lets the dGPU power off when idle, which matters on battery.
- **Steam and Lutris use the discrete GPU by default**, as do their games: their menu entries, the launcher `oculus-settings-daemon` makes for each game and the shortcuts Lutris writes all set `PrefersNonDefaultGPU`, and Software and the app bridge honor it when they start them. The per-app choice in System Settings still wins. Started any other way (links, files, a terminal), Steam and Lutris read the choice from `oculus-gpu.env`, which `oculus-settings-daemon` keeps in their configuration folders, in their startup scripts; GPU variables are kept only when `OCULUS_GPU_APP` says they were chosen for them. A running app keeps its GPU, and so do the games it starts.

## Consequences
- Larger image and a longer build; the build fails closed when NVIDIA, the kernel and the key do not line up.
- A maintainer holds the module-signing key (GitHub secret); losing or rotating it requires users to enroll the new one.
- Intel, AMD and virtual GPUs are unaffected: the NVIDIA modules load only by PCI alias.
