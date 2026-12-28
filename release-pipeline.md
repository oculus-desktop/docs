# Release pipeline

How a change in a component repository becomes a downloadable installer. Every hop is a GitHub `repository_dispatch` event, sent
with a short-lived token from the **oculus-desktop-dispatch** GitHub App (`actions/create-github-app-token`).

```
oculus-installer ─┐
oculus-initial-setup ─┤ component-updated
                  ▼
 packages ── builds RPMs, pushes ghcr.io/oculus-desktop/pantheon-repo ──┐ pantheon-repo-updated
                                                                        ▼
 os-image ── builds, signs, pushes ghcr.io/oculus-desktop/os-image ──────┐ os-image-release
                                                                         ▼
 installer ── network-install ISO + QCOW2, SHA256SUMS, cosign signatures, GitHub Release ─┐ installer-release
                                                                               ▼
 website ── writes downloads.json, the /download page reads it
```

## Tests gate every release

Each repo's `.github/workflows/test.yml` is the same stub calling `oculus-desktop/.github`'s `vala-test.yml`, which runs
`meson test` and requires 10% line coverage of the repo's Vala. Only when that passes on `main` does its `release` job
act on the repo's `.github/release` file:

* `rpm`: it tags the commit `27.0-<N+1>` and sends `component-updated` to `packages`, whose
  `scripts/follow-component-tag.sh` moves every spec to its repository's newest green tag. `granite*` and `pantheon-wayland` ship
  from release branches and are bumped by hand.
* `flatpak <app id>`: it sends `app-updated` to `flatpak-remote`.

Whatever follows a `main` by itself (`flatpak-remote` for our apps) takes the newest commit whose tests passed, never
a red one.

## Events

| Event | Sender → receiver | `client_payload` | Receiving workflow |
|---|---|---|---|
| `component-updated` | every RPM repo, after its tests → `packages` | `repo` (repository name) | `build-rpms.yml` |
| `app-updated` | every Flatpak app repo, after its tests → `flatpak-remote` | `app` (Flatpak ID), `repo` | `pipeline.yml` |
| `pantheon-repo-updated` | `packages` → `os-image` | `sha`, `source` | `build-and-push.yml` |
| `os-image-release` | `os-image` → `installer` | `image`, `image_tag`, `image_digest` | `build-images.yml` |
| `installer-release` | `installer` → `website` | `version`, `image`, `image_digest`, `base_url`, `files[]` (`name`, `url`, `sha256`) | `update-downloads.yml` |

Our own Flatpak apps (`apps.yml` entries hosted in `oculus-desktop`) are tracked at `ref: main`, so a merge to main rebuilds that app
in the Flatpak remote without a release, from the newest commit that passed its tests; third-party and elementary apps are picked up by the remote's daily run.
Senders only dispatch on pushes to `main` (component repositories) or after a successful build/sign/push, never from pull requests.
`os-image` also rebuilds nightly, and every receiving workflow has `workflow_dispatch` for manual runs.
Every os-image build first resolves the NVIDIA driver and kernel of the newest Universal Blue NVIDIA akmods image
(`os-image/nvidia/ci-select.sh`), so a new NVIDIA release is picked up by the next nightly run; while their akmods trail
Fedora's newest kernel the kernel is held back and reported as an issue (ADR 0014). The installer ISO uses the kernel of the image it is built from.

Some third-party RPMs follow their upstream's releases by themselves: every `packages/specs/oculus-*/UPSTREAM` file names a
GitHub repository, and `packages/.github/workflows/follow-upstream.yml` checks it daily (now: zypak and git-credential-manager).

## The GitHub App

* Name: **oculus-desktop-dispatch**, owned by the `oculus-desktop` organization.
* Permissions: Contents (write), Actions (write), Metadata (read).
* Installed on: `oculus-installer`, `oculus-initial-setup`, `oculus-code`, `oculus-machines`, `oculus-quill`, `oculus-cellmere`, `oculus-lectern`, `packages`, `flatpak-remote`, `os-image`, `installer`, `website`.
* Secrets `OCULUS_APP_ID` and `OCULUS_APP_PRIVATE_KEY` are organization secrets visible to all repositories. The older sending repositories
  may still carry repository-level copies of a previous key; those take precedence, so delete them when rotating.
* Rotating the key: generate a new private key in the App settings, update the organization secret, delete the old key.

## Release assets

Built by `installer` (`.github/workflows/build-images.yml`):

* `oculus-desktop-<VERSION_ID>-x86_64.iso` – network installer (about 1 GB, installer only, no desktop to try). It downloads `os-image:<VERSION_ID>` while installing, so it needs internet; the stream tag is baked into the ISO and installed systems keep following it.
* `oculus-desktop-<VERSION_ID>-x86_64.qcow2.xz` – VM disk image with **no user account**; first boot runs the initial setup.

`<VERSION_ID>` is read from `/usr/lib/os-release` inside the os-image (written by the `oculus-release` package) by `scripts/image-version.sh`, so a new release version needs no edits here.
* `SHA256SUMS`, plus a Sigstore keyless `.sig` / `.pem` for every file.

GitHub limits a release asset to 2 GiB; larger files are split into `.partNN` pieces and checksummed both whole and by part.

A QCOW2 with a known `oculus/oculus` login for local testing exists only behind `make dev-qcow2`; CI never builds it.

## Image layers
The image is built in tiers so that unchanged Fedora content keeps byte-identical layers: tier 1 (`os-image-base`) is a published image rebuilt only when its fingerprint changes (and checked daily with `dnf upgrade --assumeno`), and the Oculus layers are built on top of it. Every dry run (`publish=false`) prints which layers differ from the previous image. To roll back or force a refresh, run the workflow with `force_rebuild`, or pin `FEDORA_TIER` to an earlier `os-image-base@sha256:...`. See [ADR 0008](adr/0008-stable-image-layers.md).

## Installed systems

The installer deploys the embedded image with `bootc install to-filesystem` and sets the target image reference to
`ghcr.io/oculus-desktop/os-image:latest`, so the installed system updates from the registry. The first boot of a
fresh install runs `oculus-initial-setup` (creates the first user with systemd-homed). Nothing live-only (the
`liveuser` account, autologin, the installer) is part of `os-image`.
