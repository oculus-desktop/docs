# ADR 0054: Panel indicators that run inside a Flatpak

## Status
Accepted (2026-12-27).

## Context
An indicator was a module in `/usr/lib64/wingpanel-9`, loaded into the panel's process, so only the OS could ship one.
Omarchy bar plugins (ADR 0050) were already drawn by another process over a place the panel kept for them.

## Decision
- **The app draws its own indicator.** `com.oculusdesktop.wingpanel --indicator=<module>`, from the Platform runtime, runs
  in the app's sandbox. It loads an ordinary `Wingpanel.Indicator` module and draws it, and its popover, on a layer
  surface over the panel, attached with `oculus_panel_attach_v1` so that gala keeps it there.
- **The panel stays in charge.** It owns `com.oculusdesktop.PanelIndicators`, keeps an empty place of the right size,
  and alone decides which popover is open. A sandboxed app is told apart by its `.flatpak-info`, never by what it says.
- **Omarchy plugins use the same service**, through their manager, which alone may choose names and order. The
  `libomarchy.so` indicator module is gone. A plugin without a panel entry cannot be opened from the panel: moving onto
  it only closes what is open.
- **Allowing it is an App Services feature (ADR 0031)**, `[Manifest] PanelIndicator=yes`: asked in Software, a parent's
  for a supervised account, turned off on the app's page. Flatpak has no permission for Wayland protocols. The person's
  agent writes the compositor's grant while the feature is on.
- **The app decides how long it lives**, through the Background portal and its autostart.

## Consequences
- The grant is for the app, not only for its indicator: it can draw any layer surface, and take the keyboard. Software
  says so.
- Only apps from the Oculus remote, with a signed policy, can have an indicator, and they install for everyone.
- The compositor reads a grant when an app starts, so allowing takes effect at its next start. Turning it off removes
  the indicator at once.
- A sandboxed indicator has no `KeybindingHelper` grabs or `show_osd`, and is not on the login screen.
- The protocol is versioned: the runtime and the OS update apart. They are released in this order: Wingpanel, App
  Services and Software in the OS, then signing and the runtime, then the developer documentation.
