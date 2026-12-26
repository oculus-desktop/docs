# ADR 0051: Desktop themes, Watson and Stained Glass

## Status
Accepted. Released 2026-12-26.

## Context
The Charter says people can shape the desktop where it can be done safely, and there was one look with no way to choose
another. Three things draw the desktop, each styled its own way: the system GTK theme (the shell and Granite 7 apps),
Granite 9 (which ignores the system theme), and the Qt kit that hosts Omarchy panel plugins.

## Decision
**Two themes.** **Watson**, the look as it was, named after elementary OS, which it comes from; the default.
**Stained Glass**, Watson with translucent, blurred headers, sidebars, menus, dock, notifications and plugin panels,
slightly stained with the accent colour. Content stays opaque.

**One setting.** `theme` (`watson` or `stained-glass`) in `io.elementary.settings-daemon.interface`. Sandboxed apps read
it through the settings portal. It is chosen in Settings and in the welcome setup, with a switch above the style previews,
and the choice is hidden when the daemon has no such key.

**Three ways in.**

| What | How it follows the theme |
|---|---|
| Shell and Granite 7 apps | A second set of GTK theme names, `io.elementary.stylesheet.<accent>-glass`, which the daemon sets. Their GTK 3 files are Watson's. |
| Granite 9 apps | Granite reads `theme` from the portal and loads `Glass.scss` in place of Watson's styles. |
| Omarchy panel plugins | Our host writes `[glass]` into the files the kit already watches. The kit's popups, keyboard panels and select menu turn translucent and ask for blur. Plugins are not modified. |

**The compositor blurs what CSS asks for.** GTK 4.24 sends blur regions from `backdrop-filter`.

**A window is see-through only if it asks.** It takes the `glass` style class and then paints everything that is not a
header or a sidebar. Without the class nothing changes, so no app turns see-through by accident. Watson has no rules for
it. `Granite.ToolBox` adds it for a sidebar beside a page; Settings, Terminal, Code, Mail, Quill, Cellmere, Lectern,
Fonts, Containers, Keyring and Lighting add it themselves; Web and Monitor have not been changed. Menus are glass in every app that uses these styles.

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

**Not themed:** GTK 3 and libadwaita apps, the login screen, the panel strip and XWayland title bars.

## Consequences
- **Apps on other runtimes are unchanged.** In Fedora's runtime, Watson's theme names and the `-glass` ones both fall
  back to Adwaita. No theme extensions are published for either.
- **Release order.** The stylesheet, Granite 9 and the runtimes first, then the settings daemon, and the picker last: until
  the picker ships, nothing turns Stained Glass on. For coloured header bars: Gala, then Marble (which now builds with
  `gtk4-wayland`, `wayland-client` and `wayland-scanner`), then `oculus-craft`, then the office apps. The dock and
  notifications fall back to their old colours and can ship at any time.
- An app can learn roughly how bright the screen is behind its own header bar.
- A new app with a header or sidebar stays opaque until it adds the class.
- The vendored plugin kit differs further from upstream Omarchy.
- A Flatpak app on a runtime without the `-glass` themes falls back to plain Adwaita under Stained Glass, so the runtime
  has to be out before the picker.
- Tried in a VM on 2026-12-26, blur and the contrast protocol inside a Flatpak included. Not tried there: the panel
  plugins, real hardware and Game Mode.

## Adding a theme
1. Add a value to the `theme` enum in `oculus-settings-daemon`, and give its GTK theme name a suffix in
   `AccentColorManager`.
2. In `oculus-stylesheet`, build a variant per accent under that name: a partial laid over Watson, as `_glass.scss` is.
3. In Granite 9, add a stylesheet and have `StyleManager` load it for the value.
4. In the plugin host's `Theme.vala`, write what the kit needs, and teach the kit if it is something new.
5. Add it to the switch in Settings and in the welcome setup, with preview styles.
6. It must be opaque under high contrast and pass WCAG AA otherwise.
