# 0030. Android apps are an opt-in component on Waydroid

Status: accepted, released 2026-12-20 (without camera support).

## Decision
- What can't run in a sandbox is in the image and off until set up: our rebuild of Waydroid and `oculus-android`
  (session bridge, device manager). The app, `com.oculusdesktop.Android`, is a Flatpak.
- Setting Android up, erasing it and sharing folders are the app's own service and actions (app services, ADR 0031):
  an unprivileged system service that asks for declared actions. The image only offers `waydroid-container.service`
  to the app (`units.d`). Only folders inside the person's home can be shared.
- Android itself is Waydroid's images, as extra-data extensions: each machine downloads them from Waydroid's servers.
- Parental controls are the ones Flatpak apps have, from malcontent. Waydroid's root service applies them through a
  device-owner app inside Android, and stops Android when it can't apply an account's restrictions.
- Parents see and block Android apps next to the others (`oculus-familyd`, Screen Time), from a list root keeps. An
  install a parent agrees to opens installs until that package arrives; others arriving meanwhile are removed.
- Android's DNS lookups, for an account with a web filter, go to a forwarder running as that account, which asks the
  host's name service. Lookups an app makes over HTTPS are not caught, as with Flatpak apps.
- The app reaches the host only through its setup service and `com.oculusdesktop.AndroidBridge` (ADR 0016).

## Consequences
- `oculus-family` and Screen Time need releasing with it. No malcontent patch was needed, so the launcher doesn't know
  an Android app is blocked: opening it says so.
- No camera in Android apps: Android's external camera service rejects what v4l2loopback reports (see the spikes). The
  container gets no video or framebuffer nodes.
- NVIDIA-only machines render through `waydroid-nvidia`'s Venus mode, from the app's `Nvidia` extension (its released
  files, pinned by checksum and fetched by the machine; build provenance not verified). The image keeps only the script
  that turns it on, which uses the extension only when Oculus's remote installed it for everyone. Its render server
  runs as the account, only while Android does, and only that account reaches it. Not yet run on NVIDIA hardware.
- A release needs the device manager's signing key (`OCULUS_ANDROID_KEYSTORE_B64`), the same every time.

Test results behind this: `../android-apps-spikes.md`.
