# Inferno AoIP — AUX Bidirectional

Extension of the Inferno AoIP project to add analog audio input/output via the thin client's onboard audio jack, connected bidirectionally to the Dante network.

---

## Deployment Variants

This directory contains config for two related but distinct use cases. Choose the one that matches your setup:

### Variant A — Full Bidirectional AUX (original)

One node running three Dante devices simultaneously:
- Spotify → Dante TX (`inferno_spotify`)
- Analog in → Dante TX (`inferno_aux_tx`)
- Dante RX → Analog out (`inferno_aux_rx`)

See: `config/alsa/asoundrc-aux`, `config/systemd-user/`

### Variant B — Dedicated Dante RX → Analog Out (single-purpose node)

**This is the current architecture for dante-doos (192.168.1.25).**

A stripped-down deployment where one machine only receives from Dante and plays out via 3.5mm jack. No Spotify, no TX. Used when a separate machine (EliteDesk-01) handles all Spotify→Dante transmission.

See: `config/dante-rx-only/asoundrc`, `config/dante-rx-only/inferno-rx.service`

**Two-machine architecture:**

```
EliteDesk-01 (192.168.1.43)         dante-doos (192.168.1.25)
  Spotify → librespot                   Dante RX (inferno_rx)
      ↓ loopback ALSA                       ↓ arecord S32_LE
  inferno_spotify (TX, Dante)           plughw:2,0
      ↓↓↓ Dante network                     ↓ ALC221 DAC
                                        3.5mm analog out
```

Dante Controller must be used to subscribe dante-doos's RX channels to EliteDesk-01's TX channels.

---

## Goal (Variant A)

- **Send**: Capture analog audio from the 3.5mm aux input → transmit as a Dante TX flow
- **Receive**: Receive a Dante RX flow → play out through the 3.5mm aux output

Runs on the same HP thin client as `Inferno_AoIP` (dante-doos, 192.168.1.25), adding two extra Dante devices visible in Dante Controller alongside the existing Spotify transmitter.

## Architecture (Variant A)

```
Analog IN (3.5mm, hw:1,0)
    ↓ arecord -D plughw:1,0 (S24_LE @ 48kHz)   ← inferno-aux-tx.service
    ↓ aux_tx_in (plug: S24_LE → S32_LE)
    ↓ inferno_aux_tx (Inferno ALSA plugin, TX-only)
    ↓↓ Dante network (PTPv1 via Statime)
       ↑↑ Dante network
    ↑ inferno_aux_rx (Inferno ALSA plugin, RX-only)
    ↑ aux_rx_out (plug: S32_LE → S24_LE)
    ↑ aplay -D plughw:1,0 (S24_LE @ 48kHz)      ← inferno-aux-rx.service
Analog OUT (3.5mm, hw:1,0)
```

Two separate Inferno plugin instances are used because the plugin binds exclusive UDP ports — a second open on the same instance panics with `Address already in use`.

## Dante Device Layout

| Dante Device | DEVICE_ID | PROCESS_ID | ALT_PORT | Direction |
|---|---|---|---|---|
| Spotify TX (existing) | `9c8e99eefa060000` | 1 | 6000–6003 | TX only |
| AUX-TX | `9c8e99eefa060001` | 2 | 6004–6007 | TX only |
| AUX-RX | `9c8e99eefa060002` | 3 | 6008–6011 | RX only |

## Hardware

| Item | Value |
|------|-------|
| Codec | Realtek ALC221 (`hw:1,0`) |
| Capture formats | S16_LE, S24_LE (**S32_LE not supported**) |
| Playback formats | S16_LE, S24_LE, S32_LE |
| Sample rates | 44100 / 48000 / 96000 / 192000 Hz |
| Full-duplex | ✅ separate pcm0c / pcm0p |

## Config Files

### Variant B — Dedicated RX (dante-doos current config)

```
config/
  dante-rx-only/
    asoundrc             → Full replacement for ~/.asoundrc (one device: inferno_rx)
    inferno-rx.service   → alsaloop inferno_rx → plughw:2,0 at 10ms (Dante → analog)
    alsa-restore.service → restores ALC221 mixer levels on login (before inferno-rx starts)
```

#### Deploy (dante-doos, Variant B)

```bash
# 1. Stop and disable all old TX/AUX services
systemctl --user disable --now \
  librespot inferno-bridge inferno-keepalive librespot-watchdog \
  inferno-aux-tx inferno-aux-keepalive

# 2. Remove old unit files (the ones above + inferno-aux-rx if present)
rm -f ~/.config/systemd/user/{librespot,inferno-bridge,inferno-keepalive,librespot-watchdog,inferno-aux-tx,inferno-aux-keepalive,inferno-aux-rx}.service

# 3. Replace ~/.asoundrc with single-device config
cp config/dante-rx-only/asoundrc ~/.asoundrc

# 4. Install services
cp config/dante-rx-only/inferno-rx.service ~/.config/systemd/user/
cp config/dante-rx-only/alsa-restore.service ~/.config/systemd/user/
systemctl --user daemon-reload

# 5. Set ALC221 output volume to maximum (0 dB) and save
#    The ALC221 Master defaults to ~64% (-23 dB) which is far too quiet.
#    Setting it to 87/87 (0 dB) uses the codec's full rated output level —
#    this is safe and causes no clipping. Use the Spotify/source volume for
#    day-to-day level control.
amixer -c 2 set Master 87
alsactl -f ~/.config/asound.state store 2

# 6. Enable both services
systemctl --user enable --now inferno-rx.service alsa-restore.service

# 7. Verify
systemctl --user status inferno-rx.service alsa-restore.service
journalctl --user -u inferno-rx -f
```

> Then use **Dante Controller** to subscribe dante-doos's 2 RX channels to EliteDesk-01's TX channels.

#### Why `alsaloop` instead of `arecord | aplay`

The naive `arecord -D inferno_rx | aplay -D plughw:2,0` pipeline uses ALSA's default buffer sizes — typically 500 ms or more — creating a huge delay between the Dante stream and analog output. This makes it unusable alongside hardware Dante receivers (like the Shure MXWANI8) that output with ~10 ms latency.

`alsaloop` solves this with `-t 10000` (10 ms transfer time), keeping the pipeline latency aligned with the Dante receive latency setting:

```
Dante receive buffer: 10 ms  (set in Dante Controller)
alsaloop transfer:    10 ms  (-t 10000)
ALC221 hardware DAC:  ~1 ms
──────────────────────────────
Total:               ~21 ms
```

`alsaloop` also uses **SAMPLERATE sync** to compensate for clock drift between the Inferno PCM clock and the ALC221 hardware clock, preventing glitches over long listening sessions.

To reduce latency further (e.g. to 5 ms), change `-t 10000` to `-t 5000`. This requires the Dante latency setting in Dante Controller to also be reduced to ≤5 ms — if the Dante buffer is larger than the alsaloop transfer time, it will underrun.


#### ALSA Mixer Notes (ALC221, card 2)

The ALC221 codec has several gain stages. The correct settings for Dante RX → analog out:

| Control | Value | dB | Notes |
|---------|-------|----|-------|
| `Master` | 87/87 | 0.00 dB | **Set this explicitly** — defaults to ~56/87 (-23 dB), far too quiet |
| `Headphone` | 87/87 | 0.00 dB | Usually already at max |
| `PCM` | 252/255 | -0.60 dB | Usually already near max |
| `Speaker` | 0/87 | muted | Leave muted (not the 3.5mm output path) |

Check and set manually:
```bash
# See all levels
amixer -c 2 scontents

# Set Master to maximum
amixer -c 2 set Master 87

# Save so it survives reboot (no sudo needed — saves to ~/.config/asound.state)
alsactl -f ~/.config/asound.state store 2
```

The `alsa-restore.service` unit loads this saved state on every login before `inferno-rx.service` starts, ensuring the correct level is always active.

> **Why not use `alsactl store` (system-wide)?** That requires sudo. The user-level approach (`-f ~/.config/asound.state`) works without root and is specific to this user session.

---

### Variant A — Full Bidirectional AUX

```
config/
  alsa/
    asoundrc-aux            → Append to ~/.asoundrc (defines inferno_aux_tx,
                              inferno_aux_rx, aux_tx_in, aux_rx_out)
  systemd-user/
    inferno-aux-tx.service  → arecord plughw:2,0 | aplay aux_tx_in  (analog → Dante)
    inferno-aux-rx.service  → arecord inferno_aux_rx | aplay plughw:2,0  (Dante → analog)
    inferno-aux-keepalive.service → holds RX path open when bridge is stopped
```

```bash
# 1. Add ALSA definitions to ~/.asoundrc
cat config/alsa/asoundrc-aux >> ~/.asoundrc

# 2. Install systemd unit files
cp config/systemd-user/*.service ~/.config/systemd/user/
systemctl --user daemon-reload

# 3. Enable and start bridges
systemctl --user enable --now inferno-aux-tx.service inferno-aux-rx.service
systemctl --user enable inferno-aux-keepalive.service
```

> **Prerequisite**: `legopc` must be in the `audio` group.  
> The Ansible `base` role handles this automatically. Manual fix: `sudo usermod -aG audio legopc`



| Item | Status |
|------|--------|
| Hardware audit (ALC221) | ✅ Done |
| ALSA config written | ✅ Done |
| Systemd services written | ✅ Done |
| Live hardware test | ✅ Done (2026-04-03) |

### Live Test Results (2026-04-03, dante-doos)

**ALC221 card number:** `hw:2,0` (not `hw:1,0` — card order is: Loopback=0, HDMI=1, ALC221=2).
Always verify with `aplay -l | grep ALC` before deploying on a new machine.

**inferno-aux-tx:** ✅ Running — analog capture → Dante TX active  
**inferno-aux-rx:** ✅ Running — Dante RX → analog out active  
**inferno-aux-keepalive:** ✅ Enabled — inactive while rx bridge is running (correct)

**Bugs found and fixed during live test:**
1. `config/alsa/asoundrc-aux`: Card reference updated from `hw:1,0` to `hw:2,0` in comments
2. `config/systemd-user/inferno-aux-tx.service`: Updated `plughw:1,0` → `plughw:2,0`
3. `config/systemd-user/inferno-aux-rx.service`: The `aux_rx_out` plug does **not** work in
   capture (read) direction. Fixed: capture directly from `inferno_aux_rx` and let `plughw`
   handle S32→S24 conversion for the analog out.
4. `config/systemd-user/inferno-aux-keepalive.service`: Cannot `aplay` to an RX-only device.
   Fixed: use `arecord` from `inferno_aux_rx` to `/dev/null` to keep the subscription alive.

**Dante Controller:** 3 devices visible (Spotify-TX, AUX-TX, AUX-RX). Audio routing requires
configuring flows in Dante Controller to connect AUX-TX/RX to other Dante endpoints.

## Reference

- Parent project: `../Inferno_AoIP`
- Hardware details: `CONTEXT.md`
- Inferno repo: https://gitlab.com/lumifaza/inferno
