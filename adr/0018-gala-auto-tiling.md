# ADR 0018: Auto-tiling in Gala

- Status: Accepted

## Context
Oculus's Gala (the Pantheon compositor, a Mutter plugin) has half-screen tiling only: `toggle-tiled-left/right` and the drag
preview. It has no tiling mode that places windows automatically, no stacked tab groups and no directional focus. Pop!_OS
(Pop Shell) and COSMIC both treat auto-tiling as a headline feature, and it is the largest gap between Oculus and them.

Facts about Gala that shape the design:
- Mutter exposes what is needed: window added/removed and monitor enter/leave signals, `workareas_changed`,
  `grab_op_begin/end`, `Meta.Window.move_resize_frame` and `Workspace.get_work_area_for_monitor`. Dock and panel struts are
  already part of the work area.
- Gala animates only maximize, unmaximize and fullscreen size changes (`size_change` / `size_changed` in `WindowManager`).
- The multitasking view and the window overview read window sizes and react to `size_changed`.
- `Utils.should_reduce_motion` already returns true while Feral GameMode is active. Gala's `GameMode` tracks only whether
  any client is registered; it does not map games to windows.
- Workspaces are dynamic, so an index is not a stable identity.
- This is a downstream feature. Our changes are downstream-only and never go to elementary.

## Decision
Add auto-tiling to Gala core, in `src/Tiling/`.

- **Core, not a plugin.** It has to hook the size-change animations, the tile preview and the multitasking view. The plugin
  API is meant for additions such as picture-in-picture.
- **Layout model: a binary split tree.** A fork holds two children, an orientation and a ratio. Leaves are single windows or
  stacks (tab groups). New windows split the focused leaf along its longer side.
- **Per workspace.** Tiling is toggled for the current workspace, kept in memory only. A setting chooses the default for
  new workspaces.
- **Three layers.** `TileLayout` is pure logic over window ids and its own `Rect` struct (no `Meta` types) and is unit tested
  without a compositor. `TilingManager` listens to Mutter, applies rectangles and defers work. DBus, Settings and Quick
  Settings sit on top.
- **Stacks are in the first release**, and they are how overflow is handled: when minimum sizes cannot all fit, the newest
  window is stacked onto its sibling instead of floating.
- **Which windows tile:** normal, resizable, non-fullscreen, non-minimized, non-sticky windows that are not dialogs or
  transients. Dialogs, picture-in-picture and shell clients always float. A per-window float toggle and a
  `tiling-float-app-ids` list override this.

### Handling the risks
- **Refused or odd sizes.** Each leaf has a small state machine (pending, settled, refused). A request carries a generation
  number and the rectangle asked for. A window is accepted if it is no larger than its slot within tolerance; smaller is
  fine (terminals resizing in character cells) and sits at the slot's top-left. Larger than the slot is a refusal. Minimum
  sizes are inputs to the layout, which clamps ratios. If they cannot all fit, the newest window becomes a stack tab.
- **Loop breaker.** At most one corrective resize per generation. Three corrections for one window within 500 ms mark it
  misbehaving and float it. Nothing is resized during a user drag or while a window is mapping. All relayouts coalesce into
  one pass before redraw.
- **Fractional scaling.** Splits are in integer logical pixels, with the remainder going to the second child. Comparison
  tolerance is 2 px, a named constant.
- **Games and video.** A window that is fullscreen, or created fullscreen, leaves the layout and rejoins on exit.
  Windowed games are floated by process while GameMode is active, which needs GameMode's game list (to be verified), and a
  default float list covers Steam and Wine helper windows. While GameMode is active relayouts are instant.
- **Multitasking view and window overview.** While either is open the layout is updated logically but geometry is not
  applied. One pass runs when it closes.

### Keybindings
The obvious `Super+Arrow` family is taken: `Super+Left/Right` switch workspace, `Super+Alt+Left/Right` move a window to a
workspace, `Super+Shift+Arrow` moves to a monitor, `Ctrl+Super+Up/Left/Right` maximize and tile. Defaults, all rebindable:

| Action | Binding |
|---|---|
| Toggle tiling (this workspace) | `Super+Y` |
| Float window | `Super+G` |
| Flip split orientation | `Super+R` |
| Focus direction | `Super+Ctrl+Alt+Arrow` |
| Move or swap | `Super+Shift+Alt+Arrow` |
| Resize | `Super+Ctrl+Shift+Arrow` |
| Stack or unstack with neighbor | `Super+K` |
| Next / previous stack tab | `Super+]` / `Super+[` |

`os-image/tests/test-keybinding-conflicts.sh` loads every keybinding key from the schemas and overrides we ship plus the
GNOME and Mutter schemas, and fails on duplicates, including these proposed bindings. It already earned its keep: the
first choice for flipping a split, `Super+O`, is gnome-settings-daemon's rotation lock, so it became `Super+R`.

## Alternatives considered
- **A Gala plugin.** Rejected: too many hooks into core (animation path, overview, drag preview).
- **Master/stack layout.** Simpler, but it is a different feature and does not give arbitrary splits or mouse resizing.
- **Global on/off.** Rejected in favour of per workspace.
- **Floating overflow windows.** Rejected: overflowing windows would escape the layout. Stacking keeps them visible and
  tiled.
- **`Super+Arrow` for focus.** Rejected: it collides with workspace switching, a Pantheon convention we keep.

## Consequences
- A new, sizeable subsystem in Gala that has to be carried across upstream merges (see the upstream-merge notes). Keeping
  the engine free of `Meta` types and the hooks small limits the merge surface.
- Clients that resize in increments leave gaps; clients that refuse a size end up in a stack or floating.
- Windowed-game detection depends on a GameMode API we have not used yet; until verified, the fullscreen and float-list
  rules carry that case.
- Phase 0 answered the testing question: `MutterTestCase` can host real client windows. A small GTK client
  (`tests/src/TestClient.vala`) is started against the test compositor's private socket, shows up as a `Meta.Window`,
  honours `move_resize_frame` exactly, and is not made smaller than its own minimum size (a request for 100x100 against a
  350x250 minimum gives 350x250, which is the refusal case the state machine detects). Two things were needed: the stage
  must be shown, and the test plugin must complete map/destroy/minimize/size-change effects at once (`MockPlugin`).

## Phases
0. Spike and engine: prove a Wayland client window appears inside `MutterTestCase`; write `TileLayout` with unit tests
   including stacks; add the keybinding duplicate checker.
1. Single-monitor auto-tiling: per-workspace toggle, float rules, gaps, the state machine and loop breaker, fullscreen and
   GameMode handling, overview deferral.
2. Stacks: tab groups, overflow to stack, stack keybindings.
3. Keyboard: focus, move, resize, flip orientation, per-monitor layouts.
4. UI and DBus: Quick Settings toggle, the Multitasking page in Settings, the shortcut overlay.
5. Mouse: drag to swap or split with preview, edge-drag resize, animation polish, active-window hint.

## Implementation status
All six phases are implemented in `oculus-gala` (with the UI parts in `oculus-quick-settings`, `oculus-settings-desktop` and
`oculus-shortcut-overlay`) and covered by headless tests, including a test with two virtual monitors (a layout per monitor,
focus and move across them). None of it has run in a live session yet, and dragging a window across monitors with the
mouse is untested.

What differs from the plan above or is still open:
- **Slide, not resize.** A window that was already placed slides to its new slot (180 ms, its picture eased from the old
  position); the content itself resizes at once, because the client redraws at the new size. A new window just appears.
  Nothing slides under reduced motion or while GameMode is active, across monitors or workspaces, or while the multitasking
  view is open. The drop preview and active-window frame fade the same way.
- **Windowed games.** Gala's `GameMode` now reads the daemon's game list (`ListGames` and the register/unregister signals).
  A window whose process is a registered game, or runs under one (Wine and Proton children are found by walking parent
  processes), leaves the layout and is tiled again when the game exits. Tested with a stand-in game list, not with the
  real daemon. The default float list is still empty.
- **The state machine** differs in detail from the description: a window only counts as having refused a size once it has
  answered (or a second has passed), because a window still at its old size looks like a refusal. A refusal that teaches
  the layout a new minimum size is not counted towards the loop breaker.
- **Drag and drop:** dropping on the middle of a tile swaps, dropping in the outer quarter of an edge splits that side,
  dropping elsewhere returns the window. Dragging between monitors works through the normal monitor change; the move
  itself is tested with two monitors, the mouse drag is not.
- The default float list for Steam and Wine helper windows is empty until checked against the real applications.
