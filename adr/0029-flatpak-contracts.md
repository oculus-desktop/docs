# ADR 0029: Contractor actions from Flatpak apps, and Archives

## Status
Accepted.

## Context
Oculus preinstalled Flathub's File Roller: a libadwaita app that looks foreign on the desktop, with no actions in Files.
elementary's way of adding actions to Files is [Contractor](https://github.com/elementary/contractor), but Flatpak does
not export `.contract` files, so a Flatpak app cannot offer any. And a sandboxed archive tool needs access to what the
user clicked, without being given the home folder.

## Decision
- **Archives** (`com.oculusdesktop.archives`, `oculus-desktop/oculus-archives`) replaces File Roller. It has no filesystem
  access. libarchive does most formats; Fedora's `7zz`, `unar`, `brotli` and `lzop` are bundled for the rest.
- **`oculus-flatpak` exports contracts** (`/app/share/contractor/<app-id>.*.contract`) when an app is deployed, keeping
  only known keys and rewriting `Exec` to `flatpak run` of that app.
- **Contractor grants what was clicked.** With `X-Oculus-Grant=true` it gives the app each selected path through the
  document portal and takes the grants back when the app's process ends. `X-Oculus-OutputFolder=true` adds one new folder
  beside the file, named after it, for extracting into.
- Contracts may also set `X-Oculus-ExactMimeType` (no subtype matching) and `X-Oculus-SortOrder`. Files shows
  `Submenu` as submenus.

## Consequences
- Any Flatpak app can add actions to Files, and can ask for read access to exactly the files the user runs them on
  (Extract All also gets a writable empty folder). A contract cannot name a host command.
- The actions need Oculus's patched Flatpak and Contractor; elsewhere Archives works as a plain app.
- Reading and writing through the document portal is slower than direct access (about 2 s against 0.3 s for 5,000 small
  files and 512 MB).
- Archives that span several files (`.part1.rar`, `.7z.001`) cannot be opened: the app is given one file.
- File Roller is no longer built or published. Machines that got it from Oculus have it removed once Archives is
  installed; a copy the user installed from elsewhere stays.

Grants end with the job, including those the app's own file choosers made for it (the saved archive, or the folder picked
for Extract To). The document portal does not let an app give its own back, so the app names them on its standard output
and Contractor withdraws them. Choosers used from the Archives window keep their grants, as in any Flatpak app.
