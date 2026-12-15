# ADR 0023: Firefox and Chromium in the Oculus remote

- Status: Proposed

## Context
Firefox and Chromium were only available by switching on the Fedora Flatpak remote (ADR 0005). Both build on `org.fedoraproject.Platform`, which Oculus machines don't have, and both can get round the website filter that supervised accounts have (ADR 0021): Firefox and Chromium have their own DNS over HTTPS and proxy settings, which a child can turn on in Settings. Flatpak's filter works by name, through malcontent's NSS module, and these settings skip it.

## Decision
- **Fedora's builds, republished.** `flatpak-remote` mirrors `registry.fedoraproject.org/firefox` and `/chromium` daily (`.github/workflows/fedora-apps.yml`, `scripts/mirror-fedora-apps.sh`). Fedora's layers are untouched; `scripts/retarget-app.py` adds one layer that points `[Application]` at `com.oculusdesktop.Platform` and adds the placeholder described below. Not preinstalled. The apps keep Fedora's IDs, so a machine with both remotes sees the same ref twice.
- **A marker for the user interface.** The image's AppStream data carries `<custom><value key="com.oculusdesktop.bypasses-parental-controls">web</value></custom>`. Oculus Software shows a warning on the app's page and a confirmation before "Ask to Install" for supervised accounts. The family service reads the marker from the computer's own catalog (not from the child) and puts it in the install request; the parent's window and notification show it.
- **Policies that close the gap, only for supervised users.** `flatpak run` (our patch, `oculus-flatpak-browser-policy.patch`) binds a read-only policy over the app's own policy file when the user has a web filter list and the app has the network: Firefox `distribution/policies.json` (DoH off and locked, no proxy, no `about:config`, no add-ons) and Chromium's managed policy directory (DoH off, own resolver off, direct connection, no extensions). The files are in `/usr/share/oculus/browser-policies/`. Everyone else keeps the empty placeholder. The bind comes after the app's permissions, so overrides and flags can't remove it; an app without the placeholder (another remote's copy) is left alone.

## Why the patch and not something else
A policy file inside the image applies to every user, so ordinary users would lose add-ons and custom DNS. Neither browser's policy can depend on the user, and Chromium has no script hook. Firefox's AutoConfig could scope it; Chromium has nothing. Both browsers would then need different code. The Flatpak patch we already carry (ADR 0021, the website filter) knows who has a filter and handles both the same way.

## What is not covered
Tested in a VM on 2026-12-15, as a Standard account with a blocked site. Still possible:
- **Command-line flags to Chromium**, such as `--host-resolver-rules`. A policy can't stop a flag. Needs a terminal; blocking the Terminal app narrows it.
- **IP addresses.** A filter by name can't stop them.
- **Other browsers** and programs the child downloads into the home folder, or copies of these two that don't have the placeholder.
- **Installs through `flatpak install`**: the parent's password prompt names the ref but doesn't show the warning (only installs asked for through Software, or by the family service, do).
- Pages a browser loaded before a site was blocked stay in its disk cache until they expire.

## Consequences
- Every Firefox/Chromium update on Fedora's side is republished within a day; a change to Fedora's file layout (the policy paths) fails the `retarget-app.py` tests, not the app.
- The browsers run on our runtime, not Fedora's; their ABI matches because our runtime is Fedora's plus a few packages.
- `oculus-flatpak` changes on each Flatpak rebase: the new patch is separate from the filter patch.
