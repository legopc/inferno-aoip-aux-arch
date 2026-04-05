# Inferno AoIP — AUX / Analog Audio ↔ Dante (Arch Linux)

Connects the **onboard 3.5mm audio jack** of a headless Arch Linux machine to the Dante network via the Inferno ALSA plugin. Two deployment variants:

- **Variant A — Full Bidirectional**: Analog IN → Dante TX + Dante RX → Analog OUT
- **Variant B — Dedicated Dante RX → Analog Out**: Receive a Dante stream, play it through the 3.5mm jack

Both variants require the [Inferno ALSA plugin](https://gitlab.com/lumifaza/inferno) and [Statime](https://github.com/teodly/statime) PTP daemon. Variant A can run alongside the Spotify setup from [inferno-aoip-spotify-arch](https://github.com/legopc/inferno-aoip-spotify-arch) on the same machine.

---

## Architecture

### Variant A — Full Bidirectional

```
Analog IN (3.5mm jack, plughw:N,0)
    ↓ alsaloop (S24_LE → S32_LE via plughw)
    ↓ inferno_aux_tx  (Inferno plugin, TX-only)
    ↓↓ Dante network (PTPv1 via Statime)
       ↑↑ Dante network
    ↑ inferno_aux_rx  (Inferno plugin, RX-only)
    ↑ alsaloop (S32_LE → S24_LE via plughw)
Analog OUT (3.5mm jack, plughw:N,0)
```

### Variant B — Dedicated RX Only

```
Dante network (any TX source)
    ↓ inferno_rx (Inferno plugin, RX-only)
    ↓ alsaloop (10 ms transfer time)
    ↓ plughw:N,0 (onboard audio DAC)
3.5mm analog output
```

---

## Prerequisites — Inferno Stack

Each repo is self-contained. Set up the full stack from scratch:

### 1. System packages

```bash
sudo pacman -Syu
sudo pacman -S pipewire pipewire-alsa alsa-utils alsa-lib base-devel git speexdsp alsa-plugins
systemctl --user enable --now pipewire wireplumber
```

### 2. Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

### 3. AUR helper

```bash
cd ~ && git clone https://aur.archlinux.org/yay.git && cd yay && makepkg -si
```

### 4. Disable system time sync (REQUIRED)

```bash
sudo systemctl mask systemd-timesyncd.service
```

> **⚠️ Critical:** Statime manages the system clock. `systemd-timesyncd`, `chrony`, and `ntpd` all conflict with it. Keep time sync masked permanently.

### 5. Build Statime (PTP clock daemon with PTPv1)

```bash
cd ~
git clone --recurse-submodules -b inferno-dev https://github.com/teodly/statime
cd statime && cargo build
```

> **⚠️ Fork required:** Standard upstream Statime only supports PTPv2. Dante hardware devices use PTPv1. You **must** use the `inferno-dev` fork from the link above.

Edit `inferno-ptpv1.toml` — set `interface` to your wired NIC name:
```bash
cp config/statime/inferno-ptpv1.toml ~/statime/inferno-ptpv1.toml
# Edit: change interface = "enp1s0" to your NIC name (ip link show)
```

### 6. Statime system service

```bash
sudo cp config/systemd-system/statime-inferno.service /etc/systemd/system/
# Edit the service file: replace 'legopc' with your username, verify statime binary path
sudo systemctl enable --now systemd-networkd-wait-online.service
sudo systemctl daemon-reload
sudo systemctl enable --now statime-inferno.service
```

### 7. Build and install Inferno ALSA plugin

```bash
cd ~
git clone --recurse-submodules https://gitlab.com/lumifaza/inferno.git
cd inferno

# PipeWire syscall allowance (needed for clock operations)
mkdir -p ~/.config/systemd/user/pipewire.service.d/
cp os_integration/systemd_allow_clock.conf \
   ~/.config/systemd/user/pipewire.service.d/override.conf
systemctl --user daemon-reload && systemctl --user restart pipewire

# Build
cd alsa_pcm_inferno && cargo build --release

# Install
sudo mkdir -p /usr/lib/alsa-lib
sudo cp ../target/release/libasound_module_pcm_inferno.so /usr/lib/alsa-lib/
```

### 8. Register the plugin type

```bash
sudo cp config/alsa/99-inferno.conf /etc/alsa/conf.d/99-inferno.conf
```

### 9. Load snd-aloop (required for Variant A if running alongside Spotify)

```bash
echo 'options snd-aloop index=5' | sudo tee /etc/modprobe.d/snd-aloop.conf
sudo modprobe snd-aloop
echo 'snd-aloop' | sudo tee /etc/modules-load.d/snd-aloop.conf
```

### 10. Add user to audio group

```bash
sudo usermod -aG audio $USER
# Log out and back in for the group to take effect
```

> **⚠️ Audio group caveat:** Without this, `aplay -l` returns "no soundcards found" even though hardware exists. This applies to capture too — `arecord` will fail silently.

### 11. Enable headless operation

```bash
sudo loginctl enable-linger $USER
```

---

## Determine Your Audio Card Number

The onboard audio card number depends on what other ALSA modules are loaded:

```bash
aplay -l | grep -v HDMI | grep -v Loopback
arecord -l
```

Common ordering when `snd-aloop` is also loaded:
- Card 0: `Loopback` (snd-aloop)
- Card 1: `HDMI` (digital only — not useful)
- Card 2: Onboard analog codec ← **this is usually what you want**

> **⚠️ Always verify card number** before deploying config files. Card order varies by machine and module load order. Use `plughw:N,0` where N is the card number from `aplay -l`.

---

## Codec Compatibility Notes

The Inferno plugin requires **S32_LE** audio internally. Many onboard codecs (e.g. Realtek ALC221) do not support S32_LE capture — they max out at S24_LE. This is not a blocker: `alsaloop` via `plughw` transparently converts S24_LE ↔ S32_LE.

Always check your codec's supported formats:
```bash
arecord -D plughw:N,0 --dump-hw-params /dev/null 2>&1 | grep -A5 'Sample formats'
```

If S32_LE is not listed for capture, use `plughw:N,0` (not `hw:N,0`) — the `plughw` wrapper handles format conversion automatically.

---

## Compute Your DEVICE_ID

Each Inferno instance needs a unique 16-hex-digit DEVICE_ID, derived from the NIC MAC:

```bash
NIC=eth0      # replace with your wired NIC name
MAC=$(cat /sys/class/net/$NIC/address | tr -d ':')
echo "${MAC}0000"   # → first instance (suffix 0000)
echo "${MAC}0001"   # → second instance (suffix 0001)
echo "${MAC}0002"   # → third instance (suffix 0002)
```

> **⚠️ DEVICE_IDs must be unique** across your entire Dante network. Two devices sharing an ID will conflict. Always derive from your actual MAC address.

---

## Variant B — Dedicated Dante RX → Analog Out

### Deploy

```bash
# 1. Deploy ALSA config (edit first — see placeholders below)
cp config/dante-rx-only/asoundrc ~/.asoundrc
```

Edit `~/.asoundrc` and replace:
| Placeholder | Replace with |
|-------------|-------------|
| `YOUR_NIC` | wired NIC name (`ip link show`) |
| `YOUR_DEVICE_ID` | your DEVICE_ID (see above) |
| `plughw:2,0` | your correct audio card number |
| `Dante-RX` | your preferred name in Dante Controller |

```bash
# 2. Install services
mkdir -p ~/.config/systemd/user
cp config/dante-rx-only/inferno-rx.service ~/.config/systemd/user/
cp config/dante-rx-only/alsa-restore.service ~/.config/systemd/user/
# Edit inferno-rx.service: replace 'legopc' with your username
systemctl --user daemon-reload

# 3. Set output volume to maximum and save state
#    Many codecs default to -23 dB (far too quiet for line-level output).
CARD=2   # replace with your codec card number
amixer -c $CARD set Master 100%
alsactl -f ~/.config/asound.state store $CARD

# 4. Enable
systemctl --user enable --now inferno-rx.service alsa-restore.service

# 5. In Dante Controller: subscribe this device's RX channels to a TX source
```

### ALSA Mixer Notes

Many codecs have multiple gain stages. Check all controls:
```bash
amixer -c N scontents   # N = your codec card number
```

Key controls to verify (control names vary by codec):
- `Master` — main volume; may default to low. Set to maximum (0 dB).
- `Speaker` — leave muted if using headphone/line out jack
- `PCM` — digital volume; usually near max by default

Save to user state (no sudo required):
```bash
alsactl -f ~/.config/asound.state store N
```

`alsa-restore.service` restores this saved state on every boot before `inferno-rx.service` starts.

---

## Why `alsaloop` Instead of `arecord | aplay`

The naive `arecord -D inferno_rx | aplay -D plughw:N,0` pipeline uses ALSA default buffer sizes (~500 ms), creating unacceptable latency for real-time audio alongside other Dante devices.

`alsaloop -t 10000` (10 ms transfer time) keeps pipeline latency aligned with the Dante receive buffer:

```
Dante receive buffer:  10 ms  (set in Dante Controller)
alsaloop transfer:     10 ms  (-t 10000)
Hardware DAC:          ~1 ms
──────────────────────────────
Total:                ~21 ms
```

`alsaloop` also uses **SAMPLERATE sync** mode to compensate for clock drift between the Inferno PCM clock and the hardware audio clock, preventing glitches over long listening sessions.

To reduce latency further: change `-t 10000` to `-t 5000`, and reduce the Dante Controller latency setting to match (≤5 ms). Mismatched values cause underruns.

---

## Variant A — Full Bidirectional AUX

Adds **two** extra Dante devices visible in Dante Controller alongside an existing Spotify TX.

### Dante Device Layout

| Instance | DEVICE_ID suffix | PROCESS_ID | ALT_PORT range | Direction |
|----------|-----------------|------------|----------------|-----------|
| inferno_spotify (if coexisting) | `0000` | 1 | 6000–6003 | TX |
| inferno_aux_tx | `0001` | 2 | 6004–6007 | TX only |
| inferno_aux_rx | `0002` | 3 | 6008–6011 | RX only |

> **⚠️ Why two instances?** The Inferno plugin panics with "Address already in use" if a second process opens the same device. Separate DEVICE_IDs and non-overlapping ALT_PORT ranges give each instance its own independent UDP port binding.

### Deploy

```bash
# 1. Append ALSA definitions to existing ~/.asoundrc
#    Edit asoundrc-aux first:
#      - Set BIND_IP to your NIC name
#      - Set DEVICE_IDs using your MAC (see DEVICE_ID section above)
#      - Set hardware addresses to your codec card number (plughw:N,0)
cat config/alsa/asoundrc-aux >> ~/.asoundrc

# 2. Install services
cp config/systemd-user/inferno-aux-tx.service ~/.config/systemd/user/
cp config/systemd-user/inferno-aux-rx.service ~/.config/systemd/user/
cp config/systemd-user/inferno-aux-keepalive.service ~/.config/systemd/user/
# Edit each service file: replace 'legopc' with your username
systemctl --user daemon-reload

# 3. Enable
systemctl --user enable --now inferno-aux-tx.service inferno-aux-rx.service
systemctl --user enable inferno-aux-keepalive.service
```

### Format Conversion Chain

| Segment | Format |
|---------|--------|
| Codec capture (`plughw:N,0`) | native format (e.g. S24_LE) @ 48kHz |
| `alsaloop` via `plughw` | converts to S32_LE transparently |
| Inferno TX plugin | S32_LE @ 48kHz → Dante TX |
| Inferno RX plugin | S32_LE @ 48kHz ← Dante RX |
| `alsaloop` via `plughw` | converts from S32_LE transparently |
| Codec playback (`plughw:N,0`) | native format (e.g. S24_LE) @ 48kHz |

---

## Known Issues & Caveats

### Inferno plugin — exclusive access
The plugin does not support concurrent opens. `inferno-aux-keepalive.service` holds `inferno_aux_rx` open by capturing to `/dev/null`. Stop it before opening the device from another process.

### RX keepalive direction
`inferno_aux_rx` is capture-direction only. The keepalive uses `arecord` (not `aplay`) to `/dev/null` to hold the Dante subscription alive.

### snd-aloop subdevice conflicts
If running Spotify TX alongside AUX on the same node, use different loopback subdevices:
- Subdevice 0: Spotify (`hw:Loopback,0,0`)
- Subdevice 2: AUX if needed

Default snd-aloop provides 8 subdevices — no modprobe options needed.

### PTP socket at boot
All Inferno services wait for `/tmp/ptp-usrvclock` to exist before opening the ALSA device. If Statime is slow to start, services will retry every second until the socket appears.

---

## Firewall Ports (UDP, all inbound)

| Port | Purpose |
|------|---------|
| 4455 | Dante control |
| 8700 | Dante media |
| 4400 | Dante control alt |
| 8800 | Dante media alt |
| 5353 | mDNS (Dante device discovery) |
| 6000–6011 | Inferno ALT_PORT ranges (all instances combined) |

---

## Troubleshooting

```bash
# Find your audio codec card number
aplay -l && arecord -l

# Verify audio group membership
id | grep audio

# Test direct capture from codec
arecord -D plughw:N,0 -r 48000 -f S24_LE -c 2 -d 3 test.wav && aplay test.wav

# Check ALSA mixer levels
amixer -c N scontents

# Check services
systemctl --user status inferno-rx inferno-aux-tx inferno-aux-rx
journalctl --user -u inferno-rx -f

# Check Statime is syncing
journalctl -u statime-inferno | grep -i offset | tail -5

# Check Dante devices are advertising
avahi-browse _netaudio-arc._tcp --terminate

# Check PTP socket exists
ls -la /tmp/ptp-usrvclock
```

---

## References

- Inferno: https://gitlab.com/lumifaza/inferno (canonical), https://github.com/teodly/inferno (mirror)
- Statime fork: https://github.com/teodly/statime branch `inferno-dev`
- Spotify → Dante setup: https://github.com/legopc/inferno-aoip-spotify-arch
- Bluetooth → Dante setup: https://github.com/legopc/inferno-aoip-bluetooth-arch
