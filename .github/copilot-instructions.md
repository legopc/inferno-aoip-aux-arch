# Copilot Instructions — Inferno AoIP AUX Bidirectional

## What This Project Is

An extension to the base Spotify-to-Dante setup (`../Inferno_AoIP`) that adds
**bidirectional analog audio** through the thin client's onboard 3.5mm audio jack.

- **TX path**: Analog input (aux/line-in) → Inferno ALSA plugin → Dante TX flow
- **RX path**: Dante RX flow → Inferno ALSA plugin → Analog output (headphone/aux-out)

The same hardware node, Statime PTP daemon, and Inferno plugin from the parent project
are reused. No new PTP setup is needed.

## Relationship to Parent Project

Read `../Inferno_AoIP/.github/copilot-instructions.md` first — this project assumes all
of that context (signal chain, ALSA device layout, service startup order, DEVICE_ID
derivation, etc.).

Key difference: the parent project uses `RX_CHANNELS 0` (TX-only). This project
explores setting `RX_CHANNELS 2` and adding a capture source.

## Critical Unknown

Whether the HP thin client's onboard codec supports S32_LE capture at 48kHz is
**not yet verified**. Before writing any config, run on the live node:

```bash
arecord -l                                          # list capture devices
arecord -D hw:<card>,0 --dump-hw-params /dev/zero   # check format/rate support
cat /proc/asound/cards
```

## Inferno Plugin Parameters for Bidirectional

In `~/.asoundrc`, the `inferno_aux` device block should differ from the existing
`inferno_spotify` device in:

```
RX_CHANNELS 2          # was 0 in the Spotify-only setup
TX_CHANNELS 2
DEVICE_ID <new-id>     # must be different from the Spotify instance
ALT_PORT 6004          # must not overlap with inferno_spotify's 6000-6003
```

If a second DEVICE_ID is needed, derive it the same way as the primary:
MAC + trailing zeros to 16 hex digits — but modify the trailing byte(s) to make it unique.
Example: `9c8e99eefa060001`

## Two-Instance vs One-Instance Approach

**Option A — single instance, add RX to existing device:**
- Change `inferno_spotify` to have `RX_CHANNELS 2`, add ALSA capture routing
- Simpler, one Dante device visible in Dante Controller
- Risk: Spotify TX and AUX RX may conflict at the plugin level

**Option B — two separate instances:**
- `inferno_spotify`: TX-only (existing, unchanged)
- `inferno_aux`: TX+RX for analog I/O, separate DEVICE_ID and ALT_PORT range
- Two devices visible in Dante Controller
- More isolated; preferred if Option A causes instability

## ALSA Capture Routing Options

Once the hardware device is confirmed:
1. Direct `hw:` reference in Inferno's capture config (if Inferno supports it)
2. ALSA `dsnoop` virtual device for shared capture → feed into Inferno
3. PipeWire virtual node → ALSA loopback → Inferno (adds latency, not preferred)

## Service Notes

No new systemd service is needed unless a keepalive silence writer is added for the
RX path. The existing `statime-inferno.service` handles PTP for all Inferno instances
on the node.
