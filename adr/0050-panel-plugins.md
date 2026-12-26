# ADR 0050: Panel plugins: Omarchy bar plugins, unmodified and sandboxed

## Status
Accepted (2026-12-26). Released; not yet tried on a real desktop.

## Context
Omarchy has a large catalogue of bar plugins: QML loaded by its one Quickshell process, importing Omarchy's own `qs.Ui` and
`qs.Commons`, often calling `omarchy-*` commands and Hyprland's IPC, and declaring no permissions. The user wants them to run
unmodified in the Oculus panel. Wingpanel is GTK4, so Qt cannot be loaded into it, and Fedora's Quickshell (0.2.1) is older than
what Omarchy 4.6 ships.

## Decision
A new component, `oculus-panel-omarchy`.

- **One host process per plugin.** The host is Quickshell at the commit and patches Omarchy ships, built as `oculus-panel-host`
  with a small `Oculus.Panel` module. A Wingpanel indicator holds an empty slot for each widget; the host draws over its slot with a
  layer-shell surface.
- **gala attaches the surface to the panel** through its own global, `oculus_panel_attach_v1`, so that it hides and moves with the
  panel. It is separate from `oculus_desktop_shell_v1` so that a sandboxed host is given nothing else.
- **Sandboxed by default:** bubblewrap, a Wayland security context, a filtered D-Bus, no network and no home folder. Host actions
  (notify, open a link, a terminal) go through a broker. Permissions are proposed by a scan and allowed by the user; full access is
  an explicit per-plugin choice.
- **Reading the clipboard is a permission, enforced by mutter** (`oculus-mutter` patch `0011`): a plugin can take focus, so without
  this it could read whatever was last copied. A plugin's security context is offered the clipboard and the middle-click selection only
  when its grant says so. Copying needs nothing. Without the permission, pasting into a plugin's own fields does not work either.
- **Changing the computer's settings and seeing the user's apps are permissions:** `controls` (brightness, night light, power
  mode and Bluetooth, done outside the sandbox with Oculus's own services) and `apps` (Flatpak and the user's own apps; the
  system image's are visible to every plugin). A plugin can open a file it can see in the text editor, and update or remove
  itself, never another plugin.
- **Seeing windows' contents is its own permission, `previews`.** Our mutter offers no window-list or screen-capture protocol,
  and none is added: the lists come from the Hyprland stand-in, and a still picture of one window is drawn by gala, which answers
  the plugin manager only. The screen as a whole cannot be captured, and no plugin can send keystrokes or clicks, so the
  on-screen keyboards some plugins carry do not type.
- **Compatibility is supplied around the plugin, not by changing it:** Omarchy's QML kit, stand-ins for its commands, and a subset of
  Hyprland's IPC answered from gala and mutter.
- **The marketplace is Omarchy's.** `omarchy plugin ...` does all installing; Software and System Settings run it. A marketplace
  plugin is installed at its verified or validated commit; updates follow the repository's newest commit, as Omarchy does, and are
  automatic when automatic updates are on. An update that asks for more than before waits for the user.
- **Supervised accounts cannot add or update plugins.**

## Consequences
- We keep a copy of Quickshell and of Omarchy's kit, and move both deliberately when Omarchy does.
- The host uses Qt's private API: the package must be rebuilt for each Qt minor release.
- Not every plugin works: the `bar` kind, anything needing pacman, and most Hyprland-specific behaviour do not.
- A marketplace review is not a security audit, and unreviewed updates install automatically. The sandbox is the limit, and it does
  not stop a plugin that was given both a folder and the network from sending the folder away. An overlay can imitate a prompt.
- The permission scan is a heuristic: a plugin can need more than it proposes, and then fails until the user allows it.
