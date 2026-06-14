# Wio-WM1110 Dev Kit — Introduction

Source: https://wiki.seeedstudio.com/wio_wm1110_dev_kit_introduction/
Fetched: 2026-06-14

## Overview
- Development board based on Wio-WM1110 module (nRF52840 + LR1110)
- USB-C for power + serial via CH340C
- nRF52840 native USB NOT mentioned as routed to USB-C
- uart0 connected to CH340C for debugging
- CR1220 battery holder for RTC backup
- Various Grove ports

## Hardware Components
- Wio-WM1110 Module (nRF52840 + Semtech LR1110)
- CH340C USB-to-UART bridge (connected to uart0 of nRF52840)
- USB-C connector (goes to CH340C)
- Reset button + bootloader button
- RGB LED (WS2812)
- MicroSD card slot (SPI)
- Grove connectors (I2C, UART, Digital)
- J-Link SWD pads on bottom

## Note
- The nRF52840's native USB D+/D- lines are available on the module's edge connector pins
- The USB-C on the dev kit routes through CH340C for UART only
- For UF2 bootloader access via native USB, need to connect module's USB pins separately
