# Wio-WM1110 Dev Kit — Get Started

Source: https://wiki.seeedstudio.com/wio_wm1110_dev_kit_get_started/
Fetched: 2026-06-14

## J-Link Required for Flashing

The Wio-WM1110 Dev Kit requires a **J-Link Debug Programmer** to flash via SWD.

### Hardware Needed
- J-Link EDU / EDU Mini / Base debugger
- J-Link 9-pin Cortex M Adapter (or 4 female-to-female dupont wires)

### SWD Connection
| J-Link | Board |
|--------|-------|
| 3V3    | VTref |
| CLK    | SWCLK |
| DIO    | SWDIO |
| GND    | GND   |

### Pinout on Board
- SWD pads are at the bottom edge of the board (labeled)
- VTref = 3.3V output from J-Link (powers target detection)

### Flashing Methods
1. **SEGGER Embedded Studio** — Open project, build, debug/flash
2. **J-Link Commander (JLinkExe)** — Command-line flashing
3. **PlatformIO with J-Link** — `pio run -e wio-tracker-wm1110 -t upload --upload-port jlink`

### nRF52840 Notes
- Internal LDO + DC/DC regulators
- 64 MHz Cortex-M4F
- 1 MB Flash + 256 KB RAM
- BLE 5.3, NFC, USB (native USB on module pins)

### LED/Boot Info
- RGB LED: WS2812 on P0.06
- Boot button: P0.19
- Reset button: direct nRST
