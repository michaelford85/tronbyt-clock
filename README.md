# Tronbyt LED Matrix Clock

A DIY, self-hosted Tronbyt LED matrix clock build. This documents a complete build using a Raspberry Pi 4, an Adafruit 64x32 RGB LED Matrix (3mm pitch), and an Adafruit RGB Matrix Bonnet running the Tronberry client. The client connects over WiFi to a self-hosted Tronbyt server running in Docker on a Minisforum home server, which renders apps (clock, weather, etc.) and pushes frames to the device.

![Tronbyt LED clock — front](images/clock-front.jpg)

![Tronbyt LED clock — back showing Pi mounted](images/clock-back.jpg)

## Table of Contents

1. [Overview](#overview)
2. [Parts List](#parts-list)
3. [Architecture](#architecture)
4. [Hardware Assembly](#hardware-assembly)
5. [Software Installation](#software-installation)
6. [WiFi Configuration](#wifi-configuration)
7. [Performance Validation](#performance-validation)
8. [Adding Apps](#adding-apps)
9. [Home Assistant Integration](#home-assistant-integration)
10. [Known Issues and Fixes](#known-issues-and-fixes)
11. [Total Cost](#total-cost)

## Overview

This is a self-hosted alternative to the commercial Tronbyt — a small LED-matrix "smart display" originally derived from the Tidbyt platform. The display itself is a 64x32 RGB LED panel driven by a Raspberry Pi 4 with the Adafruit RGB Matrix Bonnet. The Pi runs the open-source Tronberry client, which connects via WebSocket to a Tronbyt server you run yourself.

Splitting the system this way (thin client on the Pi, app server elsewhere) means the Pi only has to push pixels to the panel, while the server does all the rendering. Apps are written/rendered server-side and streamed to the device.

## Parts List

| Item                                                                                     |  Price | Notes                                                |
| ---------------------------------------------------------------------------------------- | -----: | ---------------------------------------------------- |
| Raspberry Pi 4                                                                           |      — | Reused from parts bin                                |
| [Adafruit 64x32 RGB LED Matrix, 3mm pitch (PID 2279)](https://www.adafruit.com/product/2279) | $44.95 | Display panel                                        |
| [Adafruit RGB Matrix Bonnet for Raspberry Pi (PID 3211)](https://www.adafruit.com/product/3211) | $14.95 | HAT-style driver, includes IDC ribbon + power leads |
| GPIO Riser Header                                                                        |      — | Needed for PoE pin clearance on Pi 4                 |
| 5V 4A Switching Power Supply                                                             | $14.99 | Back-powers the Pi through the bonnet barrel jack    |
| Verbatim 64GB MicroSDXC                                                                  |  $9.99 | Pi OS Lite 64-bit                                    |
| Assorted PC Screws and Standoffs                                                         | $14.99 | Mounting Pi inside enclosure                         |
| 3D printed enclosure                                                                     |      — | Thingiverse — "Adafruit 64x32 RGB LED Matrix modular case" by dlongley |
| 10x2mm neodymium magnets (x8)                                                            |      — | Closure for the modular enclosure                    |
| E6000 glue                                                                               |      — | Mounts magnets into the enclosure                    |
| M3 x 8mm screws                                                                          |      — | LED panel → enclosure                                |
| Matrix Portal S3 (optional)                                                              |      — | Alternate, simpler all-in-one build path             |

## Architecture

```mermaid
flowchart LR
    PSU[5V 4A PSU] --> Bonnet
    Bonnet[RGB Matrix Bonnet] --> Panel[64x32 LED Matrix]
    Bonnet -. back-power .-> Pi[Raspberry Pi 4<br/>Tronberry client]
    Pi <-- WebSocket / WiFi --> Server[Tronbyt Server<br/>Docker on Minisforum]
    Server --> Apps[(Tronbyt Apps<br/>clock, weather, ...)]
```

Plain-text version for non-Mermaid renderers:

```
[ LED Matrix 64x32 ] <-- IDC + power -- [ RGB Matrix Bonnet ] <-- GPIO -- [ Raspberry Pi 4 ]
                                                                                  |
                                                                              WiFi
                                                                                  |
                                                                  [ Tronbyt Server (Docker, Minisforum) ]
                                                                                  |
                                                                          [ Tronbyt Apps ]
```

## Hardware Assembly

1. **Flash the MicroSD card.** Use Raspberry Pi Imager to write Raspberry Pi OS Lite 64-bit. In the Imager's advanced settings:
   - Enable SSH (password or key auth)
   - Set hostname to `tronbyt`
   - Configure WiFi SSID + password
   - Set username/password and locale
2. **Seat the GPIO riser header** on the Pi 4's GPIO pins. The riser is required because the Pi 4 PoE pins protrude above the GPIO header and would otherwise foul the bonnet.
3. **Seat the RGB Matrix Bonnet** on top of the riser.
4. **Connect power leads** — plug the MOLEX connector of the bonnet's included power cable into the LED matrix `INPUT` power socket. Strip the other ends and connect:
   - Red wire → `+` on the bonnet's terminal block
   - Black wire → `−` on the bonnet's terminal block
5. **Connect the IDC ribbon cable** between the LED matrix `INPUT` connector and the bonnet's IDC socket. Do **not** use the matrix `OUTPUT` connector — see [Known Issues](#known-issues-and-fixes).
6. **Insert the MicroSD card** into the Pi.
7. **Power on** by plugging the 5V 4A supply into the bonnet's barrel jack. The Pi is back-powered through the bonnet's GPIO header — no separate USB-C supply is needed.

## Software Installation

### 1. Update the Pi

Once the Pi boots and is reachable over SSH (`ssh tronbyt.local` or by IP):

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Deploy the Tronbyt server (Docker, on a separate host)

On the Minisforum (or any Docker host), drop this into `docker-compose.yml`:

```yaml
services:
  tronbyt:
    image: ghcr.io/tronbyt/server:2
    container_name: tronbyt
    restart: unless-stopped
    ports:
      - "8001:8000"   # 8001 on host to avoid conflict with Portainer on 8000
    environment:
      - SINGLE_USER_AUTO_LOGIN=true
    volumes:
      - ./data:/data
```

Then:

```bash
docker compose up -d
```

Browse to `http://<server-ip>:8001`, create an admin account, and add a new device. **Set the device type to "Raspberry Pi" — not "Raspberry Pi Wide"** (the Wide profile is for 128x32 panels). Copy the device ID for the next step.

### 3. Install the Tronberry client on the Pi

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/tronbyt/tronberry/HEAD/install.sh)"
```

During the prompts:

- Accept the flickering optimization (disables onboard audio and Bluetooth, isolates a CPU core).
- Server URL: `ws://<server-ip>:8001/<device-id>/ws`
- LED flags: `--led-rows=32 --led-cols=64 --led-gpio-mapping=adafruit-hat`
- WiFi SSID for auto-reconnect: your network's SSID

The installer adds `isolcpus=3` to `/boot/firmware/cmdline.txt` automatically.

## WiFi Configuration

Raspberry Pi OS Bookworm uses NetworkManager (not `netplan` or `dhcpcd.conf`). To give the Pi a static IP:

```bash
sudo nmcli device wifi connect "SSID" password "password"
sudo nmcli connection modify "SSID" connection.autoconnect yes
sudo nmcli connection modify "SSID" connection.autoconnect-retries 0
sudo nmcli connection modify "SSID" ipv4.addresses <ip>/24
sudo nmcli connection modify "SSID" ipv4.gateway <gateway>
sudo nmcli connection modify "SSID" ipv4.dns "<dns>"
sudo nmcli connection modify "SSID" ipv4.method manual
sudo nmcli connection up "SSID"
```

`autoconnect-retries 0` means "retry forever" — useful for a fixed display that should reconnect after router reboots.

## Performance Validation

After the client has been running for a few minutes:

```bash
vcgencmd get_throttled    # expect: throttled=0x0
vcgencmd measure_temp     # expect: < 55°C at idle
```

`0x0` from `get_throttled` confirms the 5V 4A supply is delivering enough current through the bonnet back-power path. Anything else (especially bits `0x50000` or `0x50005`) indicates under-voltage.

`isolcpus=3` should already be present in `/boot/firmware/cmdline.txt` (added by the Tronberry installer) — this pins the LED refresh thread to its own core and is what eliminates the visible flicker.

## Adding Apps

In the Tronbyt Manager web UI:

1. Open your device → **Add App**.
2. Pick `og-clock` (or any other app).
3. For weather-aware apps, paste an OpenWeather API key.
4. Set render interval to **1 minute**.
5. Confirm the device type is **Raspberry Pi** (not "Raspberry Pi Wide") so the app renders at 64x32.

OpenWeather's free tier allows ~1,000 calls/day. A 1-minute render interval is safe because the Tronbyt server caches weather responses server-side and reuses them across renders.

## Home Assistant Integration

The Tronbyt server exposes a REST API that can be used to control brightness from Home Assistant automations.

### Adjusting Brightness

Use a `PATCH` request to the device endpoint with a `brightness` value (range observed: 1–12):

```bash
curl -X PATCH http://<server-ip>:8001/v0/devices/<device-id> \
  -H 'Authorization: <api-key>' \
  -H 'Content-Type: application/json' \
  --data '{"brightness": 1}'
```

### Home Assistant Automations

Add `shell_command` entries to `configuration.yaml`:

```yaml
shell_command:
  tronbyt_dim: >
    curl -X PATCH http://<server-ip>:8001/v0/devices/<device-id>
    -H 'Authorization: <api-key>'
    -H 'Content-Type: application/json'
    --data '{"brightness": 1}'
  tronbyt_bright: >
    curl -X PATCH http://<server-ip>:8001/v0/devices/<device-id>
    -H 'Authorization: <api-key>'
    -H 'Content-Type: application/json'
    --data '{"brightness": 4}'
```

Then create automations triggered by sunrise/sunset:

```yaml
alias: Tronbyt Dim at Sunset
triggers:
  - trigger: sun
    event: sunset
    offset: 0
conditions: []
actions:
  - action: shell_command.tronbyt_dim
mode: single
```

```yaml
alias: Tronbyt Bright at Sunrise
triggers:
  - trigger: sun
    event: sunrise
    offset: 0
conditions: []
actions:
  - action: shell_command.tronbyt_bright
mode: single
```

## Known Issues and Fixes

| Symptom                                              | Cause / Fix                                                                                                              |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Panel shows nothing or garbled output                 | IDC ribbon cable plugged into matrix `OUTPUT` instead of `INPUT`. Move it to `INPUT`.                                    |
| Image cropped, only left half rendered                | Device type set to "Raspberry Pi Wide" in the server. Change to **Raspberry Pi** (Wide = 128x32).                        |
| Bonnet doesn't seat flush on the Pi 4                 | Pi 4 PoE header pins are taller than the GPIO header. Add a GPIO riser header between Pi and bonnet for clearance.       |
| WiFi config in `/etc/dhcpcd.conf` or netplan ignored | Bookworm uses NetworkManager. Configure via `nmcli` (see [WiFi Configuration](#wifi-configuration)).                     |
| Tempted to add a USB-C supply to the Pi               | Not needed. The Pi is back-powered through the bonnet's GPIO header from the 5V 4A barrel-jack supply. Stress-tested — `get_throttled` stays at `0x0`. |

## Total Cost

Approximately **$158**, not including the Raspberry Pi 4 (reused) and the 3D printed enclosure (printed at home).
