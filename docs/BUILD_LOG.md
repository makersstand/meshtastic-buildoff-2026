# Build Log — Wio-WM1110 Dev Kit Meshtastic Node

## 2026-06-01 — Initial Build (Windows)

- Set up PlatformIO on Windows
- Initialized meshtastic-firmware submodules
- Built `wio-tracker-wm1110` environment successfully
- Artifacts: `.uf2`, `.hex`, `.elf`, `.zip`
- Documented contest rules and requirements

## 2026-06-13 — Hardware Arrived

- Wio-WM1110 Dev Kit (SKU 114993082) delivered
- 8 days past original ETA (ordered May 25)
- Board unboxed and logged (photos to be added)

## 2026-06-14 — Linux Build & Repo Setup

- Setup SSH deploy key for makersstand GitHub org
- Cloned makersstand/meshtastic-buildoff-2026 submission repo
- Built firmware on Linux: SUCCESS in 3m32s
  - RAM: 43.2% used (107,460 / 248,832 bytes)
  - Flash: 88.0% used (716,936 / 815,104 bytes)
- Created project README, LICENSE, build log
- Pushed all artifacts to public repo

### Firmware Details

- **Version**: meshtastic-wio-tracker-wm1110-2.8.0.3feb155
- **Source**: meshtastic/firmware develop branch
- **Board**: seeed_wio_wm1110 (target: wio-tracker-wm1110)
- **SoftDevice**: s140 v7.3.0
- **Bootloader**: Adafruit UF2 (WIO-BOOT)

### Flashing Research

- Board uses Adafruit UF2 bootloader (VID 0x239A)
- USB-C connected to CH340C for serial UART
- nRF52840 native USB D+/D- available on module edge connector
- J-Link SWD required if bootloader needs recovery/replacement
- Primary flash method: double-press RESET → copy UF2 to WIO-BOOT drive

## Next Steps

- [ ] Flash firmware to board
- [ ] Verify Meshtastic boots (serial console / BLE pairing)
- [ ] Test mesh communication with second node
- [ ] Take 3+ high-res photos
- [ ] Film 30s+ demo video
- [ ] Submit via contest issue template
