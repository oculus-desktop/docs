# ADR 0027: Audio between devices, casting, and sound enhancements

- Status: Proposed

## Decision
`oculus-audio-network` is a session service, `com.oculusdesktop.AudioNetwork1`, with two interfaces on that name:
`AudioNetwork1` (`/com/oculusdesktop/AudioNetwork1`: sharing, tunnels, local network, AirPlay, send an app, casting) and
`AudioEnhance1` (`/com/oculusdesktop/AudioEnhance1`: equalizer, night mode, microphone cleanup, combined output, output
rules). It talks to the sound system through libpulse against `pipewire-pulse` and starts `pipewire -c` child processes
for filter chains. Nothing is written to the sound system's configuration, and there is no root helper. Settings are
GSettings (`com.oculusdesktop.audionetwork`, `com.oculusdesktop.audioenhance`). Front ends: the **Network** and
**Enhancements** tabs of Sound settings, the **Cast** tile in Quick Settings, and **Cast Screen…** in Display settings.

### Sharing (off by default; Sound settings → Network)
- `pipewire-pulse` ignores `auth-ip-acl` and cookies (tested: a client from an address outside the list was served), so
  it never listens on the network. A small proxy (`Proxy.vala`) listens on this computer's **Tailscale address**, port
  4713, checks the peer address against the allowed list, and only then joins the connection to the user's own
  `pulse/native` socket. At most 16 connections at a time. The `tailscale` firewalld zone allows 4713
  (`oculus-audio-network` service); no other zone does.
- Allowed: the user's **own** online devices (Tailscale's owner flag from `com.oculusdesktop.tailscale`). Optionally
  chosen devices on the **local network** that the user types in by address, on one address of this computer. The list is
  applied at once, also to a connection being set up. The firewall is not opened for the local network automatically.
- **Connecting**: the service lists a device's outputs and inputs over a short libpulse connection and loads
  `module-tunnel-source` (listen to what an output plays, or an input) or `module-tunnel-sink` (play to an output). The
  local node is `oculus-net.<device>.<remote name>`. A connection can return at login, with low (40 ms), balanced
  (100 ms) or steady (300 ms) latency. Remote names are checked before going into a module argument.
- **Send an app**: moves one playing program to a connected device's output, and back to the default output.
- **AirPlay**: sending loads `module-raop-discover` (speakers appear as outputs); receiving starts `shairport-sync`
  when installed.
- Lighting lists tunnelled sources and can follow one, or one app (ADR 0022).

### Casting (Chromecast)
- Devices are found with Avahi (`_googlecast._tcp`) or added by address. The service speaks the Cast protocol
  directly (TLS to port 8009, length-prefixed protobuf messages written by hand in `CastProtocol.vala`), launches the
  Default Media Receiver, and tells it a web address on this computer. The device's certificate is self-signed and is
  accepted only for the device found on the local network or entered by the user.
- Casting makes an output `oculus-cast.<device>` (a null sink), makes it the default so playing programs move there,
  and streams its monitor: `gst-launch-1.0 pulsesrc ! lamemp3enc` as MP3 over HTTP (chunked), served only to the
  device's address. Stopping restores the previous default output and removes the sink.
- **Screen** casting picks a screen or window through the ScreenCast portal, then encodes picture (VP8) and sound (Opus)
  into one WebM stream so they stay in step. Both are several seconds behind, which is why sound and picture are sent
  together and audio-only casting never offers video.

### Enhancements (Sound settings → Enhancements)
- **Equalizer**: ten bands per output (presets Flat, Bass boost, Voice, Treble, custom) as a filter chain in a child
  `pipewire -c` process with a generated configuration. Its virtual output `oculus-eq.<output>` becomes the default while
  active; removing it restores the old default.
- **Night mode**: a compressor from `ladspa-swh-plugins` (`sc4m`) in the same chain. Without the package the switch is
  disabled and says so.
- **Microphone cleanup**: PipeWire's echo-cancel module with WebRTC noise suppression, offered as a new input.
- **Play on several outputs**: `module-combine-sink` over the ticked outputs.
- **Automatic output**: rules "when a connector (e.g. headphones) is in use / an output appears / on this network, play
  on X", then go back when the reason ends. Network name comes from NetworkManager.
- Names put into generated configuration are limited to letters, digits and `._-:@+`; descriptions lose quotes and
  backslashes.

### Not built
- **Auracast** (Bluetooth broadcast): this adapter and BlueZ 5.88 expose no broadcast or ISO support (no BAP in the
  adapter's UUIDs, experimental features off). Deferred until hardware and PipeWire support exist.
- Choosing which devices to share: PulseAudio's protocol cannot do it, so sharing is one switch.

## Consequences
- A device allowed to connect gets the full PulseAudio protocol of this user's sound system, not just its audio: it can
  also load modules there. This is as much trust as the user themself for **own tailnet devices**, whose addresses
  Tailscale authenticates. For the **local network** the check is an IP address only, which anyone on that network can
  borrow, so it is off by default, says so in the UI, and should be used on networks the user trusts.
- A microphone is reachable by allowed devices while sharing is on.
- The tunnel adds delay. Lights that follow a tunnelled source trail the speakers of the computer that plays it. Casting
  trails by several seconds.
- Audio is not encrypted by the protocol; WireGuard carries it on the tailnet. Casting and local sharing are in the clear.
- Casting needs `gstreamer1`, and screen casting needs the PipeWire GStreamer plugin (`pipewire-gstreamer`).

## Verification
Unit tests (`oculus-audio-network`: `rules`) cover the allowed peers, the tunnel arguments (including values meant to
break out of them), the generated filter-chain configurations, name checks, rule evaluation and the Cast message
encoder/decoder. Runs against two real PipeWire instances (each with its own session bus, WirePlumber and a stand-in
Tailscale service, on loopback addresses): sharing opened the port; the allowed address was served and an address outside
the list was closed by the proxy; remote outputs and inputs were listed; a tunnel source and sink appeared as nodes;
turning sharing off refused connections; a playing program was sent to the tunnel and back; the local-network list let a
listed address in and closed another. On one instance: the equalizer made `oculus-eq.*` the default and removed it again,
microphone cleanup produced a clean input, combined output appeared and went away, a rule set the default output, and unsafe
names were refused. Casting against a stand-in Chromecast (TLS, Cast messages): connect, launch, load and stop worked,
the device fetched real MP3 data from the stream, and the default output was restored.

Not verified: two computers on a real tailnet; a real Chromecast, and screen casting (portal, VP8/WebM); AirPlay (neither
`shairport-sync` nor a speaker was available); night mode (the compressor package was not installed); the Network and
Enhancements tabs, Cast tile and Cast Screen button running in their hosts (they compile; the Sound panels and the tile
were type-checked alone); the firewall rules in a built image; Auracast.
