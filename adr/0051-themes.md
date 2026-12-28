# ADR 0051: Desktop themes, Watson, Stained Glass and Tokyo

## Status
Accepted. Watson and Stained Glass released 2026-12-26. Tokyo, the wallpapers and the new title bars are built and not
yet released.

## Context
The Charter says people can shape the desktop where it can be done safely, and there was one look with no way to choose
another. Three things draw the desktop, each styled its own way: the system GTK theme (the shell and Granite 7 apps),
Granite 9 (which ignores the system theme), and the Qt kit that hosts Omarchy panel plugins.

## Decision
**The themes.** **Watson**, the look as it was, named after elementary OS, which it comes from; the default.
**Stained Glass**, Watson with translucent, blurred headers, sidebars, menus, dock, notifications and plugin panels,
slightly stained with the accent colour. Content stays opaque, except in a flat window (below).

**Tokyo** is a third theme: Tokyo Night in the dark style and a day version of it in the light style. Its surfaces are
solid, its windows, buttons and fields square, the focused window has a 2px accent border, and the eleven accents are
retuned to its palette. It is not Watson with a layer over it: it brings its own surface colours.

**One setting.** `theme` (`watson`, `stained-glass` or `tokyo`) in `io.elementary.settings-daemon.interface`. Sandboxed apps read
it through the settings portal. It is chosen in Settings and in the welcome setup, with a switch above the style previews,
and the choice is hidden when the daemon has no such key. Tokyo is offered only when the key accepts it.

**A theme brings its wallpaper.** Each theme has a day and a night picture, shown by the light and dark styles. Choosing
a theme sets them, replacing whatever was there; nothing is saved to restore. Signing in is not a choice, so a picture
chosen afterwards stays. Watson is the British countryside and its pair is the system default, Stained Glass is an
Appalachian forest, and Tokyo is a drawn city. All six carry the official horizontal wordmark at the bottom right. The
four photographs are CC BY 2.0 or public domain, credited in `oculus-wallpapers`, where `tools/compose.py` makes the
files from the sources.

**Tokyo's shape reaches the shell through CSS variables.** The stylesheet sets `--window-radius`, `--control-radius`,
`--dock-background`, `--dock-opacity` and `--bubble-background`; the dock, panel and notifications read them with their
former values as fallback, so an older stylesheet changes nothing.

**Three ways in.**

| What | How it follows the theme |
|---|---|
| Shell and Granite 7 apps | A second set of GTK theme names, `io.elementary.stylesheet.<accent>-glass`, which the daemon sets. Their GTK 3 files are Watson's. |
| Granite 9 apps | Granite reads `theme` from the portal and loads `Glass.scss` in place of Watson's styles. |
| Omarchy panel plugins | Our host writes `[glass]` into the files the kit already watches. The kit's popups, keyboard panels and select menu turn translucent and ask for blur. Plugins are not modified. |

**The compositor blurs what CSS asks for.** GTK 4.24 sends blur regions from `backdrop-filter`.

**A window is see-through only if it asks.** It takes the `glass` style class and then paints everything that is not a
header or a sidebar. Without the class nothing changes, so no app turns see-through by accident. Watson has no rules for
it. `Granite.ToolBox` adds it for a sidebar beside a page; Terminal, Code, Quill, Cellmere and Lectern add it
themselves; Marble adds it for flat windows; Web and Monitor have not been changed. Menus are glass in every app that
uses these styles.

**Flat windows are built with Marble.** A flat window has no header bar of its own: a page and its header read as one
surface, often beside a sidebar. Under Stained Glass the whole window is glass. An app gets this from Marble and writes no
theme code. It uses `Marble.FlatPage` (append its header bar, then what it shows), `Marble.FlatSidebar`, or
`Marble.FlatLayout` for the two side by side, and marks a layout of its own with `Marble.Flat.page ()` and
`Marble.Flat.sidebar ()`. A header bar that lives in the page is not the window's title bar, so the window's `titlebar` is
set to a hidden widget.

The contract between Marble and a theme is three style classes, which an app never writes itself:

| Class | On | Watson, and a theme without these rules | Stained Glass |
|---|---|---|---|
| `glass` | the window | nothing changes | see-through |
| `background glass-pane` | a flat page | solid background | one pane of glass with its header, 88% solid, 10% accent |
| `sidebar glass-pane` | its sidebar | a sidebar | 75% solid, as other sidebars |

Marble adds `glass` only when every part of the window is painted, so a window with a part that is none of these stays
solid. On the page, lists, list views, column views and grid views are the glass itself, and cards, boxed lists, entries,
spin buttons and drop-downs are a faint tint on it. Document text keeps its own background, and high contrast is solid.
The page is denser than a sidebar because it is mostly text.

Settings (and so its plugs), Lighting, Keyring, Mail, Containers, Fonts, Atelier, Cabinet, Drift and the shortcut overlay
are built this way. Apps with header bars of their own stay as they are. AppCenter, Stamp, Marquee, Feedback, Onboarding
and the pairing plug have not been checked for flat windows.

**How much shows through.**

| Surface | Solid | Accent |
|---|---|---|
| Headers, sidebars, menus, plugin panels | 75% | 10% |
| Notifications | 80%, as before | 10% |
| Dock | its own translucency | 30%, or the stain does not show |
| A header bar in an app's own colour | 60% | none |

**Contrast.** Under high contrast every surface that Stained Glass adds is solid and unstained; the dock and notifications
are unstained and as see-through as they are in Watson. Body text on 75% glass is at least 4.7:1 (WCAG
AA) for all eleven accents, over a black wallpaper in the light style and a white one in the dark style. This is computed
from the colour values, without the header gradient; dimmed text and the 60% coloured header bars are not covered by it.

**Coloured header bars ask the compositor.** Whether white or black text reads better on one depends on what is behind the
window, which the app cannot see. `Marble.Brand` draws the bar and asks Gala through a new Wayland protocol,
`oculus_contrast_v1`, whose answer is only "light text" or "dark text". Gala answers for the app's own window. Every Flatpak may bind it: Mutter has it on the
list of globals sandboxed apps see, so no app is named anywhere. What an app can learn is limited instead. Gala reads
only the top of an ordinary window or dialog, across its whole width, at most four times a second, and never a pop-up,
whose place the app chooses. An app can still work out roughly how bright that strip of screen is.

**This widens a design rule.** Granite's `STANDARDS.md` keeps blur and transparency mainly for passing things such as
notifications and the dock. Stained Glass also puts them on headers and sidebars, because the person chose it, and keeps
the rule's condition that high contrast is opaque.

**Terminal and Code follow the theme.** Tokyo has its own colours in both, and Watson and Stained Glass share a set.
Colours a person chose stay.

**Gala draws each theme's title bar** for windows that do not draw their own (Qt, SDL, libdecor), from the values the
stylesheets use.

**Not themed:** GTK 3 and libadwaita apps, the login screen and XWayland title bars, which `mutter-x11-frames` draws. The
top panel is solid under Tokyo and as before under the other two.

## Consequences
- Choosing a theme loses the wallpaper a person had set; they can set it again.
- Tokyo has no GTK 3 files of its own: GTK 3 apps look as under Watson.
- **Apps on other runtimes are unchanged.** In Fedora's runtime, Watson's theme names and the `-glass` ones both fall
  back to Adwaita. No theme extensions are published for either.
- **Release order.** The stylesheet, Granite 9 and the runtimes first, then the settings daemon, and the picker last: until
  the picker ships, nothing turns Stained Glass on. For coloured header bars: Gala, then Marble (which now builds with
  `gtk4-wayland`, `wayland-client` and `wayland-scanner`), then `oculus-craft`, then the office apps. The dock and
  notifications fall back to their old colours and can ship at any time.
- An app can learn roughly how bright the screen is behind its own header bar.
- A new app with a header or sidebar stays opaque until it adds the class. A new flat app gets glass by using Marble's
  flat widgets.
- The vendored plugin kit differs further from upstream Omarchy.
- A Flatpak app on a runtime without the `-glass` themes falls back to plain Adwaita under Stained Glass, so the runtime
  has to be out before the picker.
- Tried in a VM on 2026-12-26, blur and the contrast protocol inside a Flatpak included. Not tried there: the panel
  plugins, real hardware and Game Mode.

## Adding a theme
1. Give it a day and a night wallpaper, and name them in the daemon's `ThemeWallpaper`.
2. Add a value to the `theme` enum in `oculus-settings-daemon`, and give its GTK theme name a suffix in
   `AccentColorManager`.
3. In `oculus-stylesheet`, build a variant per accent under that name: a partial laid over Watson, as `_glass.scss` is.
4. In Granite 9, add a stylesheet and have `StyleManager` load it for the value.
5. In the plugin host's `Theme.vala`, write what the kit needs, and teach the kit if it is something new.
6. Add it to the switch in Settings and in the welcome setup, with preview styles.
7. It must be opaque under high contrast and pass WCAG AA otherwise.
