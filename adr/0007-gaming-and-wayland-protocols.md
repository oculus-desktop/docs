# ADR 0007: Gaming, power and Wayland protocol work

- Status: Proposed

## Context
Oculus Desktop needs tray icons (StatusNotifierItem), game-friendly power and display behavior, and the Wayland protocols that Qt, SDL, GLFW, Electron and portal-based apps expect. Research (2026-12-04, mutter `main` 51.1, gala `main`, wayland-protocols `main`) found:

- mutter implements `xdg-session-management`, InputCapture, color management and VRR as a `refresh-rate-mode` monitor property.
- mutter lacks `xdg-decoration`, `wp_tearing_control_v1` and any GlobalShortcuts API. Gala draws no server-side frames.
- `ext-zones` does not exist; the experimental protocol is `xx-zones-v1`, with no mutter implementation and little client adoption.

## Decision
- **Power:** replace `power-profiles-daemon` with `tuned` + `tuned-ppd` (Fedora `ppd-service`, same `net.hadess.PowerProfiles` D-Bus API). Add `gamemode`; the Wingpanel power indicator holds the Performance profile while GameMode has clients.
- **Downstream only:** all patches (panel-sni, panel-power, applications-menu, dock, gala, portals, settings-display, settings-desktop) live on `oculus/*` branches of our repositories. They are never sent to elementary (see ADR 0002), and each carries a header with its removal condition.
- **Prefer gala-side implementation** of Wayland globals (like `PantheonShell`) over patching Fedora's mutter. A mutter patch is allowed only where gala cannot reach (frame insets for server-side decorations, async page flips for tearing).
- **Scope notes:** `xx-zones-v1` is a gated stretch item. Super+1-9 targets elementary `dock`, not Plank.
- **Gaming defaults:** ship `steam-devices` (Steam Input and VR udev rules; Flatpak Steam cannot install them itself) and keep `vm.max_map_count` at Fedora's 1048576, which many Proton games require. Host gamescope/mangohud are not shipped: Flathub's Steam uses its own extensions, and the Oculus build of Steam includes them (ADR 0014).

## Consequences
- tuned-ppd's behavior and profile mapping must be checked against panel-power, quick-settings and settings-power on a running system.
- Server-side decorations and tearing may force us to carry a patched mutter, which Fedora will not maintain.
- Features that need real hardware (VRR, HDR, tearing, direct scanout) cannot be covered by CI alone.

## Spike result: xdg-decoration (2026-12-05)
Desk spike against mutter 51.1 sources and the running VM; no prototype code was written because the findings settle the question.

- **Protocol binding is easy.** A gala-side `zxdg_decoration_manager_v1` follows the `PantheonShell.vala` pattern. The `xdg_toplevel` resource's user data is mutter's role object, which has a readable `surface` property, so `Meta.WaylandSurface.get_window()` maps it to a `Meta.Window` without a mutter patch.
- **Geometry is the blocker.** For Wayland windows mutter derives `custom_frame_extents` only from the client's `xdg_surface.set_window_geometry` (`meta-window-wayland.c`), and the field is private. The frame rect is always a sub-rectangle of the buffer. A titlebar drawn by gala above the surface therefore lies outside the frame rect, so maximize, tiling, placement and struts ignore it: a maximized window's titlebar would sit under the panel.
- **A mutter patch would fix it.** Server-side insets amount to negative top extents (`top = geometry.y - titlebar_height`), so constraints, maximize and tiling treat the titlebar as part of the frame. That needs a new libmutter API plus a patched Fedora `mutter` rebuild, which the repo has no precedent for (`REBUILD` specs are documented in `local-build.sh` but none exist today).
- **The gala side is the larger cost.** Titlebar renderer (title, buttons from `button-layout`, hover/pressed states, dark style, scale), move and resize grabs, double-click maximize, window menu, resize edges (there is no client shadow region to grab), accessibility.
- **The payoff is small today.** Without the protocol, Qt, SDL and libdecor clients already draw their own client-side decorations, so windows are decorated, only inconsistent in look. Answering `client_side` changes nothing visible.

Decision (revised 2026-12-05): pursue server-side decorations. The desk spike recommended deferral; the owner chose to build it, so the spike was followed by a prototype.

## Prototype result: xdg-decoration (2026-12-05)
- **Design.** A patched Fedora `mutter` (`packages/specs/oculus-mutter`, one patch) adds `meta_window_set_server_frame_inset()`. The frame rect is the client geometry grown by the inset, so constraints, maximize, tiling and struts all treat the titlebar as part of the frame. `xdg_toplevel` configure sizes subtract the inset, and the inset is ignored while fullscreen.
- **Gala side.** `src/ServerDecorations.vala` serves `zxdg_decoration_manager_v1` (server side unless the client asks for client side, switchable at runtime). `src/Widgets/ServerTitlebar.vala` draws the titlebar from `Meta.Prefs.get_button_layout()`.
- **Verified in the VM** with a hand-written Wayland client: the client receives `server_side` and is configured to its own geometry; the titlebar renders with the layout from `button-layout`; the close button closes the client; maximize fills the work area with the titlebar directly under the panel (client configured 1280x735); unmaximize restores size and position; a `client_side` request draws no titlebar and no inset; ordinary CSD windows still maximize. A move grab that took over the press also swallowed the button release, so presses on buttons now skip the grab.
- **Verified in the VM:** drag-move, double-click, fullscreen (inset dropped), dark style, popups and transients (placement, flip and slide constraint adjustments, KCalc menus; needs the third mutter site in `constrain_custom_rule`), resize edges (8 invisible handles just outside the frame; edge and corner drags), real Qt6 (KCalc), Chromium (Spotify) and libdecor 0.2.5 and SDL3 (Wayland driver) clients (neither draws its own bar; maximize configures 1280x735), Chromium menus and submenus (Spotify), KCalc File and Settings menus; popup placement, flip and slide re-run on the oculus2 RPMs with identical results.
- **Not yet verified:** hover resize cursors (handles set none), multi-monitor and HiDPI scale (the VM display only offers 1280x800, so scale 1.5 and 2 are rejected). **Window menu:** right-click on the titlebar opens Gala's own menu (verified: opens at the pointer, Maximize works). **Not in the 8.6.2-9 RPM:** the window menu and resize handles are not in the 8.6.2-9 RPM (they need a new Gala tag).
- **Cost.** We now carry a patched mutter: rebuild it on every Fedora mutter update, and Gala requires it (`Requires: mutter >= 51.1-1.oculus1`). Removal condition: upstream mutter or Gala gain server-side decorations.
