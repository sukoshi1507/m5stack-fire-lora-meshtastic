# Hardware notes — M5Stack Fire v2.7 + Module LoRa868 v1.2

Tested device: **M5Stack Fire v2.7** (ESP32-D0WDQ6-V3, 16 MB flash, 4 MB PSRAM) stacked with
**Module LoRa868 v1.2** (SKU M029-V12) and an M5Stack GNSS unit (AT6668, 115200 baud) on Grove C.

## LoRa radio — Module LoRa868 v1.2

- RF module: **E22-900M22S** (Semtech **SX1262**, 850–930 MHz, up to +22 dBm).
- SPI bus (fixed): `MOSI=G23`, `MISO=G19`, `SCK=G18` (shared with the display and SD card).
- The board has **11 DIP switches** to route `NSS`, `BUSY`, `RST` and `IRQ` to the host:

| Signal | Candidates on Core/Fire | Switch set to ON on the tested unit |
|---|---|---|
| NSS (CS) | G0, G5, G12, G15 | **G5** (`G0:0 G5:1 G12:0 G15:0`) |
| BUSY | G2, G36 | **G2** (`G2:1 G36:0`) |
| RST | G13, G25 (G25 = speaker) | **G13** (`G13:1 G25:0`) |
| IRQ (DIO1) | G35, G34, G26 | **G35** (`G35:1 G34:0 G26:0`) |

- Avoid `G0`/`G12` (strapping pins), `G15` (10 × SK6812 LEDs), `G25` (speaker) and
  `G26`/`G36` (Grove B). The combination above is the clean one.
- SX1262 specific settings: **TCXO on DIO3 = 3.0 V** (value used by M5Stack's own LoRa868 v1.2
  example), **DIO2 as RF switch**.

```c
#define USE_SX1262
#define LORA_SCK 18
#define LORA_MISO 19
#define LORA_MOSI 23
#define LORA_CS 5
#define LORA_RESET 13
#define LORA_DIO1 35          // IRQ
#define LORA_DIO2 2           // BUSY
#define SX126X_CS LORA_CS
#define SX126X_DIO1 LORA_DIO1
#define SX126X_BUSY LORA_DIO2
#define SX126X_RESET LORA_RESET
#define SX126X_DIO2_AS_RF_SWITCH
#define SX126X_DIO3_TCXO_VOLTAGE 3.0
```

## Display and buttons

- 2.0" ILI9342C IPS 320×240, SPI shared with the radio: `CS=14`, `DC=27`, `RST=33`, `BL=32`.
- 3 buttons, active-low, driven through Meshtastic's two-way rocker input driver
  (`INPUTDRIVER_ENCODER_TYPE 2`):

| Button | GPIO | Rocker role | Meshtastic effect |
|---|---|---|---|
| A (left) | G39 | `INPUTDRIVER_TWO_WAY_ROCKER_LEFT` | up in menus / previous screen (short); repeat scroll / fast previous (long) |
| B (middle) | G38 | `INPUTDRIVER_TWO_WAY_ROCKER_BTN` | select / validate / open page menu (short) |
| C (right) | G37 | `INPUTDRIVER_TWO_WAY_ROCKER_RIGHT` | down in menus / next screen (short); repeat scroll / fast next (long) |

So the device is fully usable standalone: page navigation, menu, messages and settings on screen,
without a phone. Screen off and shutdown are available from the Home and System menus.

## GPS on Grove C

- Grove **C (blue)** is UART2: `G16 = RX`, `G17 = TX`, 5 V, GND — same as the M5GO Bottom.
- The LoRa868 v1.2 does not use G16/G17, so there is no conflict.
- AT6668 GNSS unit runs at **115200 baud**; Meshtastic probes 9600 / 115200 / 38400 automatically.
- Variant defines `GPS_RX_PIN 16`, `GPS_TX_PIN 17`.

## Flash layout used by Meshtastic

| Offset | Content |
|---|---|
| `0x1000` | bootloader |
| `0x8000` | partition table |
| `0xe000` | boot_app0 (OTA data) |
| `0x10000` | application (`app` / ota_0, 0x250000) |
| `0x260000` | OTA slot (`flashApp` / ota_1, 0x0A0000) |
| `0x300000` | LittleFS (`spiffs`, 0x100000) |

## Flashing

Build (PlatformIO):

```bash
git clone -b m5stack-fire-lora https://github.com/sukoshi1507/firmware.git
cd firmware
pio run -e m5stack-fire-lora
```

Flash the generated files with esptool:

```bash
esptool -p /dev/ttyACM0 -b 921600 write-flash \
  0x1000  .pio/build/m5stack-fire-lora/bootloader.bin \
  0x8000  .pio/build/m5stack-fire-lora/partitions.bin \
  0xe000  ~/.platformio/packages/framework-arduinoespressif32@3.20017.241212+sha.dcc1105b/tools/partitions/boot_app0.bin \
  0x10000 .pio/build/m5stack-fire-lora/firmware-m5stack-fire-lora-2.7.26.65f93e6.bin \
  0x300000 .pio/build/m5stack-fire-lora/littlefs-m5stack-fire-lora-2.7.26.65f93e6.bin
```

Or flash the merged factory image at `0x0` plus LittleFS at `0x300000`:

```bash
esptool -p /dev/ttyACM0 -b 921600 write-flash 0x0 firmware-m5stack-fire-lora-2.7.26.65f93e6.factory.bin
esptool -p /dev/ttyACM0 -b 921600 write-flash 0x300000 firmware/M5Stack-Fire-LoRa868_0x300000.bin
```
