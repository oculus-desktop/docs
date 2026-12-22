# ADR 0037: Dictation with Myna

## Status
Accepted.

## Context
Oculus had no system-wide speech to text. The only speech code was Marquee's own whisper.cpp voice search, which
could not type into other apps. [Myna](https://github.com/canonical/myna) (Canonical, AGPL-3.0) is an offline dictation
system: push to talk, local models, the text typed into the focused app through an IBus engine. It supports GNOME, Xfce
and Plasma, is pre-1.0 and changes its wire formats between releases. The desktop PC has an Intel NPU and an NVIDIA GPU;
the laptop has an NVIDIA GPU and no NPU.

## Decision
- **Native RPMs, no fork.** `packages/specs/oculus-myna` builds the upstream release tarball with downstream
  `oculus-myna-*.patch` files, and follows upstream releases daily like our other packages: a release the patches do not
  apply to fails the build and opens an issue. Nothing is sent upstream to Myna; the patches stay with us. Only the
  daemon and the server are built (no GTK programs), against Fedora's crates and Python packages.
- **Our own packages only where Fedora has none**, each with a `FEDORA` marker so it gives way when Fedora ships the
  package (and a `RAWHIDE` marker when Rawhide does): `openvino-genai` and `openvino-tokenizers`, `ctranslate2` (CUDA 13
  with sm_75 to sm_120 kernels, built against negativo17's toolkit through a per-package `BUILDREPO`), `faster-whisper`,
  `python-av`, and the Rust crates `rtrb`, `ogg` and `lewton`. Nothing comes from PyPI or crates.io.
- **One engine choice per session** (`--adapter oculus`, a downstream patch): the Intel NPU through OpenVINO GenAI when
  there is one and its model is installed; otherwise CUDA on mains power; otherwise the CPU. On battery CUDA is skipped,
  because a resident CUDA context held the desktop GPU at about 21 W against about 9 W idle. Power state is read from
  sysfs on every session. The server unloads the model after 30 idle seconds.
- **Models are never in the image.** Turning dictation on (Settings or onboarding) runs `oculus-myna-models`, which
  downloads Whisper small, and the OpenVINO build on machines with an NPU, then enables the Myna user services. They are
  disabled by default.
- **Interface.** Settings > Keyboard > Dictation (on or off, language, sounds). An onboarding page, offered once to new
  and to existing accounts (the returning-user path shows it alone). A Wingpanel indicator, `oculus-panel-dictation`,
  that follows `com.canonical.Myna.Dictation` and registers as a client so Myna does not fall back to notifications.
  Myna's own HUD is not built. Super+V runs `myna-desktop --toggle` as a default custom shortcut.
- **Marquee** keeps recording and end-of-speech detection but sends the audio to Myna's server over its socket, and
  downloads no model. Its Flatpak gets `--filesystem=xdg-run/myna` and nothing else new.
- **CUDA runtime.** The image installs negativo17's `libcublas` with the NVIDIA userspace stack.

## Consequences
- The image grows by the OpenVINO and CUDA runtimes (`libcublas` alone is about 540 MiB).
- A Myna release can break our patches; the daily job then holds the previous release and opens an issue.
- Marquee voice search needs dictation turned on, and fails with a message to turn it on otherwise.
- Speech stays on the computer, but the Myna socket is reachable by anything running as the same user. A sandboxed
  app can reach it only with `xdg-run/myna`.
- Not yet measured: laptop battery power and dGPU wake cost (CUDA on battery stays off until then), real children's
  voices in Marquee, and Qt and Flatpak text injection under gala.
