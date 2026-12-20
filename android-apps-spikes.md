# Android apps (Waydroid): spike results, 2026-12-19

Run in a VM of the released image 45.20261218.0 (kernel 7.3.9-300.fc45, SELinux enforcing, software graphics), with
Fedora's waydroid 1.6.3-2 and the LineageOS 20 Vanilla/MAINLINE images of 2026-09-27 and 2026-10-22.

| # | Spike | Result |
|---|---|---|
| 1 | Rust binder | **Pass so far.** Android boots (~21 s) and installs an app. Large transfers were not stressed. |
| 2 | Root-owned images | **Pass with a change.** `waydroid init -i` does not work (Fedora ships no channel URLs); a symlink at `/etc/waydroid-extra/images` does. A Flatpak update moving it is untested. |
| 3 | waydroid-nvidia | **Wiring only.** Venus mode in the VM: the render server runs as the account, only that account reaches its socket, Android loads the proxy libraries and reaches the server; SurfaceFlinger then finds no EGL configuration (the VM has no GPU). Rendering needs NVIDIA hardware. |
| 4 | EAC | Not run: needs real hardware. |
| 5 | SELinux, firewall | No denials from Waydroid itself seen; it puts `waydroid0` in the trusted zone. Not a full audit. |
| 6 | Parental primitives | **Pass, except what needs Google.** A test app became device owner (`dpm set-device-owner`). It blocks installs (even from root) and suspends apps; the `shell` (adb) user can't call it, lift the block, unsuspend, remove it or uninstall it. Ownership and blocks survive a restart. Not tried: adding a Google account, Play Protect, Play updates. |
| 7 | DNS filtering | **Pass.** A port-53 redirect to a forwarder running as the user applies malcontent's block list, subdomains included. UDP only; strict Private DNS not tried. |
| 8 | Window app ID | Not observed. The composer holds a `waydroid.` prefix; menu entries are `waydroid.<pkg>.desktop` with `Categories=X-WayDroid-App`. |
| 9 | Camera | **Fails.** Android lists a v4l2loopback node and the camera app opens it, but the external camera HAL takes only MJPEG with a reported buffer of at most 2 bytes per pixel; v4l2loopback 0.15.4 reports 4 whatever the writer asks. |
| 10 | Shared folders | **Pass with bindfs.** Read, write, mkdir and rename work; files stay owned by the user on the host; the media library lists a picture after an explicit scan. An ID-mapped bind mount was read-only (`EOVERFLOW`). |
| 11 | Play link | Not run: needs the GApps image. |

## Changes to the design

- Images: `/etc/waydroid-extra/images` symlink, not `init -i`.
- Without 3D acceleration Waydroid picks Mesa and SurfaceFlinger crashes; set `ro.hardware.egl=swiftshader` and
  `ro.hardware.gralloc=default`.
- The container freezes when idle and `lxc-attach` then hangs: the root service must unfreeze before applying policy.
- Device manager: take commands through a `ContentProvider.call` that requires uid 0 (a broadcast cannot tell root from
  `shell`). It only needs to block and suspend; after lifting the block, root installs with `pm install`.
- Unsuspend everything before releasing ownership: suspensions outlive `clearDeviceOwnerApp()`.
- Reapply policy at every session start: a suspension was lost when Android restarted within seconds of setting it.
- Flush Android's DNS cache when the web filter changes; names already resolved stay reachable.
- The `X-WayDroid-App` marker is a category, not a desktop key (malcontent patch).
- Fedora's package enables `waydroid-container` when installed, so the image build must disable it.
- Shared folders: `bindfs --force-user=1023 --force-group=1023 --create-for-user=<uid> --create-for-group=<gid>`, so `bindfs`
  joins the image; trigger a media scan when a shared folder changes on the host.
- Confirmed: starting the container makes `/dev/video0` mode 0777.
- SystemUI's keyguard crash-looped during the first boot, then stopped. Cause unknown.

## Camera

Not built. Ways in: a v4l2loopback patch (size compressed formats sensibly; upstream, or our own signed module), or our
own camera provider overlaid in the container (Android sources to build and keep in step with the image).

## Found while building the rest

- Android's storage service only shows folders mounted after it booted: the root service has them mounted again then.
- `lxc-attach` changes the owner and mode of a file passed as stdin: root works on its own copy of a user's APK.
- D-Bus on SELinux can't pass a directory descriptor from a home: the setup service takes a path and opens it as the user.

## Built so far (`oculus-android/`)

Tried as installed packages in an enforcing VM: install rules, updates, blocking, shared folders, removal cleanup, and
Android booting before and after NVIDIA mode. Not tried: GApps and Google Play, the web filter as packaged, anything on
real hardware.
