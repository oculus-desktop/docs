# ADR 0053: Oculus Photos, from elementary Photos

## Status
Accepted (2026-12-26).

## Context
`com.oculusdesktop.photos` was built from the latest elementary release, 8.0.2. Importing a WebP image aborted it
(os-image#29). Upstream's `master` had a fix but no release, the app was on GTK 3, and it had no tests.

## Decision
- **Our own repository, `oculus-desktop/oculus-photos`,** from upstream `master`, with elementary's history and an `upstream`
  remote. Upstream changes are merged by hand. The port rewrites most UI files, so later merges will conflict there.
- **GTK 4 and Granite 9,** matching the GTK 3 app except where Granite 9 draws something differently. The version
  follows the Platform (27.0).
- **The app ID stays `com.oculusdesktop.photos`,** so libraries carry over. Settings are copied once from the old
  schema names.
- **Libraries come from the Platform** (gexiv2, LibRaw, libgphoto2, geocode-glib). Images are read through the
  platform's image loaders, which adds HEIF, AVIF and JPEG XL. Most phone HEIC files are HEVC and need Extra Codecs.
- **The plugin system is gone.** The slideshow transitions are built in.
- **The system's file actions** (Compress To, File History, Bluetooth) come from `Marble.Contractor`, shared with
  other apps.

## Consequences
- A green push to `oculus-photos` `main` rebuilds the Flatpak (`release-pipeline.md`).
- A tool window can no longer be dragged outside the Photos window.
