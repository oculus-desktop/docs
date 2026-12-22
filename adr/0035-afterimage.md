# ADR 0035: A frame holder between the greeter and the session

- Status: Accepted

## Context
The greeter runs in its own gala (greetd starts `gala` in greeter mode). On login greetd waits for it to exit, then starts
the user's session, and a second gala. For the seconds in between nothing owns the display: the kernel puts its fbdev
framebuffer back on the CRTCs, which shows the console (text and cursor), until the new gala takes over.

It has to look like one session. The greeter's panel and wallpaper stay, the dock appears, and the rest of the indicators
follow. The solution has to work on nvidia-open (`nvidia-drm modeset=1 fbdev=1`), i915, amdgpu and virtio.

## Decision
`oculus-afterimage` (Vala, RPM, socket-activated root service) holds the greeter's last frame on the display through DRM:

1. The greeter fades its widgets and calls `com.oculusdesktop.gala.Afterimage.Prepare`. Gala unblurs the wallpaper,
   hides the greeter's window group, writes `/run/oculus-afterimage/frame-<x>x<y>.png` per monitor and sends `hold`
   to the helper.
2. While gala still owns the display, the helper opens every DRM device with an active CRTC and makes a dumb buffer
   holding the frame for each CRTC, in its current mode. It keeps the devices open. That stops the kernel from
   restoring the framebuffer console, which happens only when the last user of a device goes away.
3. The helper polls for DRM master. When the greeter's compositor exits and master is free, it sets the buffers on
   their CRTCs and drops master again at once.
4. The user's gala takes master as usual, shows the same frame in an overlay above everything, sends `release` (the
   helper closes the devices), lets the top panel slide in behind the frame, then fades it out. The dock starts then,
   and wingpanel slides in the indicators the greeter did not have. The indicators the greeter had were in the frame
   and appear at once.

Why not paint the fbdev console: the stock Fedora kernel has `CONFIG_FB_DEVICE` off, so there is no `/dev/fb0` to map
(found on the first hardware run). Dumb buffers need only CREATE_DUMB, MAP_DUMB, ADDFB and SETCRTC, which every driver
with a display has, nvidia-open (`nvidia-drm modeset=1`) included.

Every step that fails leaves the login as it was: the helper missing, the frame unwritten, a hold refused. The overlay
goes after 8 seconds whatever happens, and the helper lets go after 30.

## Who may do what
The socket is world-writable, and the helper checks the peer: only `greetd` (the greeter's compositor) may `hold`;
only a person's session or root may `release`. The helper reads pictures only from a directory that only greetd and root can
write.

## Alternatives
- Paint `/dev/fb0` and rely on the kernel restoring it: no such node on the stock kernel.
- One compositor for both: no, the greeter runs as a different user, with a different bus.

## Risks to check on hardware (tests/hardware-spike.sh)
- Between the old compositor's exit and the helper's mode set the screen can go black. The helper polls every 2 ms,
  but how long the driver takes differs (nvidia-open is the one to watch).
- The next compositor's own first mode set can blink too.
- Several monitors: each active CRTC gets the picture closest in shape, scaled to fit.

## Consequences
- `kmsconvt@tty1` conflicts with the helper's service, so no console starts in the gap.
- Everything the helper needs ships in its RPM: the binary, the units, tmpfiles and the SELinux module.
