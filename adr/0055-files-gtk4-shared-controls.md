# ADR 0055: Files on GTK 4, and the file controls apps share in Marble

## Status
Accepted (2026-12-27).

## Context
`oculus-files` was the last of our apps on GTK 3, with libhandy and Granite 6. Web, Files, Strata and Archives each had
their own location bar, and Strata and Archives their own copies of Files' views. Files is GPL-3.0; Marble is LGPL.

## Decision
- **Files moves to GTK 4, Granite 9, libadwaita and Marble.** It looks as it did except where Granite 9 draws something
  differently.
- **One navigation bar, `Marble.NavigationBar`, in Web's design,** for Web, Files, Strata and Archives. Files keeps its
  chevron crumbs inside the field, with search as the left button.
- **The grid, list and column views are Marble controls** on `Gtk.GridView` and `Gtk.ColumnView`, with breadcrumbs, an
  editable label, the sidebar additions, the split header bars and the tab style.
- **Marble stays LGPL, now version 3 or later.** No GPL code moved into it: the controls were written again from
  descriptions of how the apps behave, by an agent that did not read the applications' source.
- **Each app was switched only after its before and after screenshots were approved.**

## Consequences
- `libfiles` and its plugins are on GTK 4, and `Files.Plugins.Base` changed with them.
- A change to a file view, the location bar or the sidebar is made in Marble and reaches every app that uses it.
- Files has its own file chooser for the portal; it is built on the same views.
- Terminal and Code are on Granite 7 and keep their own tabs.
