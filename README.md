# Meshtastic Build-Off 2026 — Wio-WM1110 Dev Kit

**Makers Stand** — [makersstand.com](https://makersstand.com)

---

## Project Description

A portable LoRa mesh communication node built on the **Seeed Studio Wio-WM1110 Dev Kit**, flashed with Meshtastic firmware. Designed for the Makers Stand community to use at markets, workshops, and outdoor events — providing encrypted text messaging and GPS location sharing without any cellular or WiFi infrastructure.

The Wio-WM1110 module combines an **nRF52840 MCU** (BLE 5.3, NFC) with a **Semtech LR1110** radio (LoRa + GNSS + WiFi geolocation scanning) in a compact all-in-one package. This project demonstrates how to take this module from factory-fresh to fully operational as a Meshtastic mesh node, with pre-built firmware binaries and detailed flashing instructions.

### Purpose

- **EDC mesh communicator** — carry it anywhere, communicate off-grid
- **Market/event tool** — coordinate with vendors and attendees at Makers Stand events without cell service
- **Learning platform** — reference build for anyone wanting to use the Wio-WM1110 with Meshtastic

---

## How It Works

1. The nRF52840 runs the **Meshtastic firmware**, handling BLE for smartphone pairing and mesh networking protocol
2. The **Semtech LR1110** provides LoRa radio for long-range mesh communication (1-10+ km line-of-sight)
3. The LR1110's **built-in GNSS** reports GPS position to the mesh
4. **WiFi geolocation scanning** (passive, no WiFi connectivity) provides hybrid positioning when GPS is unavailable
5. The mesh automatically routes messages node-to-node, extending range through the network
6. The **Meshtastic mobile app** (iOS/Android) pairs over BLE for configuration and messaging

---

## Hardware BOM

| Component | Description | Cost |
|-----------|-------------|------|
| Wio-WM1110 Dev Kit (SKU 114993082) | nRF52840 + Semtech LR1110 (LoRa + GNSS + WiFi geolocation) | ~$32.90 |
| USB-C cable | Power and serial debug | ~$3.00 |
| 3D-printed enclosure (optional) | PLA, custom design by Makers Stand | ~$1.00 |
| **Total** | | **~$37** |

### Pin Mapping

| Function | nRF52840 Pin | Board Label |
|----------|-------------|-------------|
| LoRa CS | P1.12 | NSS |
| LoRa SCK | P1.13 | SCK |
| LoRa MOSI | P1.14 | MOSI |
| LoRa MISO | P1.15 | MISO |
| LR1110 IRQ | P0.02 | DIO1 |
| LR1110 RESET | P1.10 | RST |
| LR1110 BUSY | P1.11 | BUSY |
| GPS TX | P0.24 | TX1 |
| GPS RX | P0.25 | RX1 |
| RGB LED | P0.06 | LED |
| BOOT Button | P0.19 | BOOT |
| I2C SDA | P0.05 | Grove SDA |
| I2C SCL | P0.04 | Grove SCL |

---

## Tech Stack

- **MCU**: Nordic nRF52840 (ARM Cortex-M4F, 64 MHz)
- **Radio**: Semtech LR1110 (LoRa + GNSS + WiFi scan)
- **Firmware**: Meshtastic (C++, Arduino framework, PlatformIO)
- **BLE**: nRF52840 native BLE 5.3
- **Toolchain**: PlatformIO, GCC ARM Embedded, SEGGER J-Link
- **License**: MIT

---

## Firmware

Built from [meshtastic/firmware](https://github.com/meshtastic/firmware) `develop` branch, target `wio-tracker-wm1110`.

### Version

```
meshtastic-wio-tracker-wm1110-2.8.0.3feb155
```

### Build from Source

```bash
# Prerequisites: PlatformIO
pip install platformio

# Clone Meshtastic firmware
git clone https://github.com/meshtastic/firmware.git
cd firmware

# Initialize submodules
git submodule update --init --recursive

# Build for Wio-WM1110
platformio run -e wio-tracker-wm1110
```

### Pre-built Artifacts

All artifacts are in the `firmware/` directory:

| File | Description |
|------|-------------|
| `.uf2` | UF2 bootloader image (drag-and-drop flash) |
| `.hex` | Intel HEX (J-Link / PlatformIO upload) |
| `.elf` | ELF debug binary |
| `.zip` | OTA update package (nRF DFU) |

---

## Flashing

### Method 1: UF2 Drag-and-Drop (if bootloader present)
1. Connect board to computer via USB-C
2. Double-press the **RESET** button to enter bootloader mode
3. Board appears as a `WIO-BOOT` mass storage drive
4. Copy `firmware/*.uf2` to the `WIO-BOOT` drive
5. Board automatically resets and runs firmware

### Method 2: J-Link SWD (required for initial flash / bootloader recovery)
1. Connect J-Link debugger to the SWD pads on the board:
   - `VTref` → `VTref`
   - `SWCLK` → `SWCLK`
   - `SWDIO` → `SWDIO`
   - `GND` → `GND`
2. Flash with PlatformIO:
   ```bash
   platformio run -e wio-tracker-wm1110 -t upload --upload-port jlink
   ```
3. Or use J-Link Commander directly:
   ```bash
   JLinkExe -device nRF52840_xxAA -if SWD -speed 4000 -autoconnect 1 -commandfile flash.jlink
   ```

### Method 3: Serial 1200bps Touch (via CH340 USB-UART)
1. Connect board via USB-C
2. Send 1200 baud break signal on the CDC ACM serial port to trigger bootloader
3. Upload via PlatformIO:
   ```bash
   platformio run -e wio-tracker-wm1110 -t upload
   ```

---

## Features

- **Encrypted mesh messaging** — text communication across the LoRa mesh, all messages are AES-256 encrypted
- **GNSS position reporting** — automatic GPS location sharing via LR1110 GNSS
- **BLE smartphone pairing** — configure and monitor via the Meshtastic mobile app
- **WiFi geolocation** — passive WiFi AP scanning for hybrid positioning when GPS is obstructed
- **RGB LED status** — visual indication of mesh state, messages, and errors
- **Grove expansion** — I2C/UART Grove connectors for sensors (temperature, humidity, air quality)
- **MicroSD logging** — data logging to microSD card slot
- **OTA updates** — wireless firmware updates via nRF DFU over BLE

---

## Usage

1. **Power on** — Connect USB-C or 3.7V LiPo battery to the battery header
2. **Pair** — Open the Meshtastic mobile app, scan for the device over BLE
3. **Configure** — Set region (US 915 / EU 868 / etc.), channel name, and radio preferences
4. **Mesh** — Deploy multiple nodes within range. Messages sent to the channel reach all nodes
5. **Extend** — Add Grove sensors, enable microSD logging, or set up as a stationary MQTT gateway

### Modes

| Mode | Use Case |
|------|----------|
| **Handheld** | Carry as EDC, pair with phone for messaging |
| **Stationary** | Desk node, always-on, connected to USB power |
| **Repeater** | Position between two areas to extend mesh range |
| **Sensor gateway** | Attach environmental sensors, log to SD |

---

## Build Log

See [docs/BUILD_LOG.md](docs/BUILD_LOG.md) for the complete development timeline.

---

## Submission Checklist

- [x] **Hardware selected and ordered** — Wio-WM1110 Dev Kit (SKU 114993082)
- [x] **Hardware received** — June 13, 2026
- [x] **Meshtastic firmware built** — Artifacts in `firmware/`
- [ ] **Meshtastic firmware flashed and tested** — Waiting on hardware test
- [ ] **3+ high-resolution photos** — To be added after hardware assembly
- [ ] **30-second+ demo video** — To be filmed after hardware assembly
- [x] **Public GitHub repository** — This repo
- [x] **Documentation** — README, build log, BOM, flashing guide
- [ ] **Submission via contest issue template** — Pending hardware testing

---

## Links

- [Contest Landing Page](https://landing-page.seeedstudio.com/Meshtastic_Build-Off.html)
- [Official Contest Repo](https://github.com/Seeed-Projects/meshtastic-build-off-2026)
- [Submission Template](https://github.com/Seeed-Projects/meshtastic-build-off-2026/issues/new?template=submission.yaml)
- [Seeed Product Page — Wio Tracker 1110 Dev Board](https://www.seeedstudio.com/Wio-Tracker-1110-Dev-Board-p-5799.html)
- [Seeed Wiki — Wio-WM1110 Dev Kit Introduction](https://wiki.seeedstudio.com/wio_wm1110_dev_kit_introduction/)
- [Seeed Wiki — Get Started](https://wiki.seeedstudio.com/wio_wm1110_dev_kit_get_started/)
- [Seeed Wiki — Hardware Overview](https://wiki.seeedstudio.com/wio_wm1110_dev_kit_hardware_overview/)
- [Seeed Official GitHub — Board Design Files](https://github.com/Seeed-Studio/Seeed_Wio_WM1110_Dev_Board)
- [Meshtastic Firmware](https://github.com/meshtastic/firmware)
- [Meshtastic](https://meshtastic.org)
- [Makers Stand](https://makersstand.com)

---

*Built with ❤️ by Makers Stand for the Meshtastic Build-Off 2026*
