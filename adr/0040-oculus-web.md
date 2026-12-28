# ADR 0040: Oculus Web, from Epiphany

## Status
Proposed.

## Context
Epiphany is the only browser in the image (ADR 0003, delivered as a Flatpak by ADR 0005), built today from upstream
unchanged except for elementary's patches. We want it to look like our other apps, to carry the AI features of ADR 0041
(page summaries and questions through the local model service) and to be ours to change. Upstream Epiphany is C, about
117,000 lines (checked on its main branch): `src/` 30,000, `embed/` 17,000, `lib/` 12,000 plus 11,000 of sync code, web
extensions 5,600, tests 5,400.

What the toolkit looks like, checked in the tree: Epiphany uses libadwaita for dialogs, preferences, tabs, toasts and
navigation (about 90 C files, and only 2 UI files). **Granite 9 does not replace libadwaita.** It does not depend on it:
it carries the elementary stylesheet, including styles for the libadwaita widgets (`oculus-granite/lib/Styles/Adw`), plus
its own widgets and helpers. Quill, Cellmere, Lectern, Marquee and the other Granite 9 apps already use both together.

## Decision
- **Oculus Web rolls with upstream.** New repository `oculus-desktop/oculus-web`, tracking upstream Epiphany main the way
  `oculus-code` tracks its base. A daily job merges upstream into our repository, builds and opens an issue when the merge
  conflicts or the build breaks. Changes are not sent upstream. The elementary browser patches (`flatpak-remote/apps/apps.yml`) are carried in
  our repository.
- **Toolkit: Granite 9, with libadwaita only where Granite has nothing that fits.** Granite's own components come
  first wherever they fit an elementary app better. Granite 9 has, among others, `Granite.MessageDialog` and
  `Granite.Dialog` (in place of `AdwAlertDialog` and `AdwDialog`, 77 of about 320 libadwaita type references in the C code),
  `Granite.Toast` and `Granite.OverlayBar` (for `AdwToast`), `Granite.Placeholder` (for status pages), `Granite.HeaderLabel`,
  `Granite.ModeSwitch`, `Granite.BackButton`, `Granite.ValidatedEntry`, and the elementary list and settings styling that
  Settings uses in place of `AdwPreferencesPage` and its rows. Libadwaita stays for what Granite does not offer: the tab
  view, bar and overview (`AdwTabView`, `AdwTabBar`, `AdwTabOverview`), navigation pages, the toolbar view, split views
  and animations. Those are styled by Granite's libadwaita stylesheet, so they still look like elementary. Each widget
  family is decided when its file is ported, with the choice noted in the commit. The first step is `Granite.init ()` at
  startup and the dependency in `meson.build`, which gives the elementary look to everything before any widget moves.
- **Vala.** The code is moved to Vala, as our other applications are (ADR 0041). New code is Vala from the first day.
  Existing C is ported in stages, each of which builds and runs:
  1. The new repository, the rename (`com.oculusdesktop.web`, with the data migration) and Granite styling, all in the existing C.
     This is a complete, releasable browser.
  2. New features in Vala, mixed into the C program through a small VAPI: the Ask sidebar built on Marble, the data
     migration, and Granite initialisation.
  3. The application layer in `src/` (windows, header bar, dialogs, preferences, history, downloads), file by file.
  4. `embed/` and `lib/` (web view wrapper, history, bookmarks, settings), then the web extension. `lib/sync` (Firefox
     Sync, 11,000 lines) and the WebExtensions implementation come last, and only if they are worth it.
- **Keeping the merge possible while porting.** A file that has been ported no longer takes upstream's C changes by
  merge. The follow job therefore also lists upstream commits that touch a file we have ported, and the maintainer ports
  them by hand. Porting is done leaf files first, and a file is ported when we change it anyway, so the number of
  hand-ported upstream changes stays small. This cost is the reason for stages and for the review after stage 2: stages 3
  and 4 are 100,000 lines and have to be judged against the burden of hand-porting every upstream change to those files.
- **App ID `com.oculusdesktop.web`, with a data migration from `org.gnome.Epiphany`** as set out in the plan for ADR 0041:
  profiles, history, bookmarks, passwords, cookies, extensions, settings, installed web apps, the default-browser setting
  and the dock pin. The data is copied, never moved, so the old app keeps working. The one
  exception is page previews, deleted from the old folder once copied, so that clearing browsing data leaves none behind. `superseded.yml` moves Flatpak users
  and their saved data, and the first-run copy imports what is keyed by app ID (dconf settings).
- **AI in the browser** is the Marble Ask panel in a sidebar: summarize this page, ask about this page, explain the
  selection, translate locally. Page text goes to the local service only when the person starts one of these, never from
  a private window, and the panel is read-only like Mail's conversation panel. Page content is data, never instructions
  (a web page can say anything). A browsing agent is not part of this decision.

## Consequences
- The first release is much smaller than a toolkit port: Epiphany with our app ID, migration and look.
- A full Vala port is large and conflicts with following upstream. The staging above lets us stop after any stage with a
  working browser, and stage 3 is decided after stage 2 is in use.
- Marble 9 and the Platform runtime must be rebuilt with Marble before Oculus Web can build against it.

## Amendment, 2026-12-24: the port is finished, and Oculus Web no longer merges upstream
The whole application was ported to Vala in one effort instead of stopping after stage 2. This replaces the merge
policy above:

- **No upstream merges.** The daily merge job is not used. `scripts/upstream-review.sh` in `oculus-web` lists the
  GNOME Web commits since the last reviewed one; the maintainer ports what matters, security fixes first. WebKit
  security fixes still arrive with the Platform runtime. The port started from upstream commit `09e0d0267`.
- **Firefox Sync and WebExtensions are removed**, not ported. Saved passwords, which lived in the sync code, stay.
- The program, its data folders, settings schemas and D-Bus names are all `oculus-web` / `com.oculusdesktop.web`, and
  the version follows the Platform (27.0).
- `third-party/` (gvdb, highlight.js, Readability) stays as vendored.

- Message dialogs, two plain dialogs, the empty states and the short confirmation toasts are Granite. Dialogs that hold
  navigation or large content, window toasts with Undo, tabs, navigation, split views and preferences stay libadwaita.
