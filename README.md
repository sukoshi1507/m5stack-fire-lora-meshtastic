# Meshtastic for M5Stack Fire + LoRa868 v1.2

Custom [Meshtastic](https://meshtastic.org/) firmware variant for the **M5Stack Fire v2.7**
stacked with the **M5Stack Module LoRa868 v1.2** (E22-900M22S / SX1262) and an optional GNSS
unit on Grove C.

Based on Meshtastic stable **v2.7.26** (`54e0d8d`), built against the upstream pull request
branch [`sukoshi1507/firmware:m5stack-fire-lora`](https://github.com/sukoshi1507/firmware/tree/m5stack-fire-lora)
(PR [#12723](https://github.com/meshtastic/firmware/pull/12723)).

![cover](assets/cover.svg)

## Tested hardware

- **M5Stack Fire v2.7** (ESP32-D0WDQ6-V3, 16 MB flash, 4 MB PSRAM — PSRAM not used)
- **M5Stack Module LoRa868 v1.2** (SKU M029-V12, E22-900M22S / SX1262)
- Optional: M5Stack GNSS unit (AT6668 / ATGM336H-family) on **Grove C** (blue, UART)

Everything below was validated on a real unit: display, 3 buttons, SX1262 radio on EU_868 /
LongFast (869.525 MHz, 22 dBm), Meshtastic Web client over USB, GPS fix and satellites, and
an over-the-air exchange with a second Meshtastic device.

## Download & flash

Prebuilt binaries are in [`firmware/`](firmware/) and attached to the latest release.

### Fastest — merged factory image (esptool)

```bash
esptool -p /dev/ttyACM0 -b 921600 write-flash 0x0 firmware-m5stack-fire-lora-2.7.26.65f93e6.factory.bin
esptool -p /dev/ttyACM0 -b 921600 write-flash 0x300000 firmware/M5Stack-Fire-LoRa868_0x300000.bin
```

The factory image contains bootloader, partition table, OTA data and application. The second
command writes the LittleFS partition.

### Component flash (same layout as `firmware/`)

| Offset | File |
|---|---|
| `0x1000` | `firmware/M5Stack-Fire-LoRa868_0x1000.bin` (bootloader) |
| `0x8000` | `firmware/M5Stack-Fire-LoRa868_0x8000.bin` (partition table) |
| `0xe000` | `firmware/M5Stack-Fire-LoRa868_0xe000.bin` (boot_app0) |
| `0x10000` | `firmware/M5Stack-Fire-LoRa868_0x10000.bin` (application) |
| `0x300000` | `firmware/M5Stack-Fire-LoRa868_0x300000.bin` (LittleFS) |

### M5Burner

`m5burner.json`, `firmware/` and `assets/cover.png` follow the M5Burner user-custom package
layout. Flash the files at the addresses in their names.

> Hardware requirement: the LoRa868 v1.2 DIP switches must be set to route NSS→G5, BUSY→G2,
> RST→G13 and IRQ→G35. See [docs/hardware.md](docs/hardware.md).

## Hardware

| Function | Detail |
|---|---|
| MCU | ESP32-D0WDQ6-V3, 240 MHz, 16 MB flash, 4 MB PSRAM (not used) |
| Radio | SX1262 (E22-900M22S), 868 MHz, up to +22 dBm |
| LoRa pins | SCK=G18, MISO=G19, MOSI=G23, NSS=G5, RST=G13, BUSY=G2, DIO1/IRQ=G35 |
| Radio options | TCXO 3.0 V on DIO3, DIO2 as RF switch |
| Display | 2.0" ILI9342C 320×240 (ILI9341 driver), CS=G14, DC=G27, RST=G33, BL=G32 |
| Buttons | two-way rocker: A=G39 left/up/previous, B=G38 middle/select/validate, C=G37 right/down/next |
| GPS | Grove C (blue UART): RX=G16, TX=G17, 5 V — 115200 baud, auto-detected |
| Buzzer | G25 |

See [docs/hardware.md](docs/hardware.md) for the full pinout, DIP-switch table and flash layout.

## Build from source

```bash
git clone -b m5stack-fire-lora https://github.com/sukoshi1507/firmware.git
cd firmware
pio run -e m5stack-fire-lora
```

## What the variant adds

- `variants/esp32/m5stack_fire_lora/` — new environment `m5stack-fire-lora`:
  SX1262 with the LoRa868 DIP-switch pinout, 2.0" ILI9342C display, two-way rocker input
  driver for the 3 buttons, GPS on Grove C.
- `boards/m5stack-fire.json` — M5Stack Fire board definition with **PSRAM disabled**
  (same approach as upstream `boards/ttgo-tbeam.json`): with the ESP32 Arduino 2.0.x SDK,
  enabling PSRAM adds ~4.8 KB of IRAM and overflows the 128 KB IRAM segment for this feature
  set.

## Using it

- **Left (A)**: up / previous page. **Middle (B)**: select / validate / open page menu.
  **Right (C)**: down / next page. Long presses on left/right scroll lists or fast-switch
  pages. Screen off and shutdown are in the Home and System menus.
- **Radio**: select your region (e.g. EU_868) in Settings → LoRa on first boot; the node
  listens on the LongFast preset by default.
- **GPS**: plug an M5Stack GNSS unit into Grove C; the first cold fix takes about 30 s and
  satellites appear on the GPS page once fixed.

## License

Firmware is distributed under the **GPL-3.0** license, like
[meshtastic/firmware](https://github.com/meshtastic/firmware). See [LICENSE](LICENSE).
