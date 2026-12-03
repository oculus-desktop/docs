# ADR 0003: Epiphany as the sole preinstalled browser

- Status: Accepted

## Context
The base image should ship one capable browser without bundling Firefox or Chromium. Users also expect web apps and common media to work.

## Decision
Ship **GNOME Web (Epiphany)** with the full GStreamer codec set (via RPM Fusion and Cisco OpenH264), Flathub enabled out of the box, and native PWA support (web apps installed as desktop apps). No Firefox or Chromium in the base image.

## Widevine and DRM boundary
The base OS image does **not** ship Widevine or other proprietary, uncertified DRM blobs. Users who need DRM-protected streaming install a Flatpak browser (for example from Flathub) that handles its own CDM. The image provides Flathub and the portals to make that easy.

## Rationale
- Epiphany is a native GTK/WebKitGTK app that integrates with the platform and is maintained in Fedora.
- Keeping proprietary CDMs out keeps the image redistributable and legally simple, and avoids us taking responsibility for certification.
- Flatpak browsers are sandboxed and update independently of the OS image.

## Consequences
- Some streaming services will not play DRM content in Epiphany. Docs must say so clearly.
- WebKitGTK compatibility is lower than Chromium for some sites. PWA and Flatpak escape hatches mitigate this.
