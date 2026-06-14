# Wio-WM1110 Dev Kit — Hardware Overview

Source: https://wiki.seeedstudio.com/wio_wm1110_dev_kit_hardware_overview/
Fetched: 2026-06-14

## Pinout

### Wio-WM1110 Module Edge Connector (2x 1.27mm pitch)
- 40 pins total (20 per side)
- Includes: nRF52840 native USB D+/D-, SWD, GPIO, I2C, SPI, UART

### Dev Kit Breakout
- All module pins broken out to labeled headers
- SWD pads (bottom edge): VTref, SWDIO, SWCLK, GND
- USB-C: Power + CH340C UART (uart0)
- No dedicated USB for nRF52840 native USB

### Key Pin Mapping
| Function | nRF52840 Pin | Board Label |
|----------|-------------|-------------|
| UART0 TX | P0.06 | TX0 (to CH340) |
| UART0 RX | P0.08 | RX0 (to CH340) |
| RGB LED  | P0.06 | - (WS2812) |
| BOOT     | P0.19 | BOOT button |
| I2C SCL  | P0.19 | Grove SCL |
| I2C SDA  | P0.20 | Grove SDA |
| SPI SCK  | P1.15 | SD card |
| SPI MOSI | P1.14 | SD card |
| SPI MISO | P1.13 | SD card |
| SPI CS   | P1.12 | SD card |
| LR1110 NSS | P0.17 | - |
| LR1110 BUSY | P0.13 | - |
| LR1110 DIO1 | P0.09 | - |

### Power
- USB-C Bus: 5V
- CH340C powered by USB
- nRF52840 powered by 3.3V regulator
- CR1220 for RTC backup

## J-Link SWD Connection
| J-Link | Board SWD Pad |
|--------|---------------|
| VTref (pin 1) | VTref |
| SWDIO (pin 7) | SWDIO |
| SWCLK (pin 9) | SWCLK |
| GND (pin 4)   | GND |
