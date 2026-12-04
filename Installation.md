# Installation

## Requirements

- LilyGO T-Deck or T-Deck Plus (ESP32-S3, 16 MB flash, 8 MB PSRAM)
- [PlatformIO](https://platformio.org/) (platform `espressif32@6.9.0`, Arduino core 2.0.17)
- a USB cable

PlatformIO fetches the libraries (LVGL 9.2, TFT_eSPI, ArduinoJson 7) itself.

## Web flasher (easiest)

Open **[steitec.github.io/t-boot](https://steitec.github.io/t-boot/)** in Chrome or Edge on a desktop computer,
connect the T-Deck by USB and click **Install T-Boot** (first install) or **Update T-Boot** (keeps everything).
The browser asks for the serial port; pick the T-Deck (often "USB JTAG/serial debug unit"). Switch the T-Deck off
and on when it is done.

If the T-Deck is not found, hold the trackball pressed while plugging in USB to enter download mode.

## Install a release (no build needed)

Download the images from the [latest release](https://github.com/steitec/t-boot/releases/latest) and flash them
with [esptool](https://docs.espressif.com/projects/esptool/) or a browser-based flasher such as
[esptool-js](https://espressif.github.io/esptool-js/):

| File | Use | Flash to |
|---|---|---|
| `t-boot-<version>-full.bin` | first install: bootloader, partition table, otadata, T-Boot | `0x0` |
| `t-boot-<version>-update.bin` | update of an installed T-Boot | `0x20000` |

```bash
esptool.py --chip esp32s3 write_flash 0x0 t-boot-<version>-full.bin
esptool.py --chip esp32s3 write_flash 0x20000 t-boot-<version>-update.bin
```

The full image erases the NVS (WiFi credentials, T-Boot settings) but leaves installed slots alone. The update image
keeps everything; it only fits while the partition table stays the same.

## Build and flash

```bash
git clone https://github.com/steitec/t-boot.git
cd t-boot
pio run                 # build
pio run -t upload       # flash bootloader, partition table, blank otadata and the launcher
pio device monitor      # serial log (115200 baud)
```

`scripts/tboot_flash.py` adapts the upload to the partition table:

- The launcher goes into the `factory` partition at `0x20000`.
- Instead of the Arduino bootloader, the T-Boot bootloader (`bootloader/prebuilt/`) is written to `0x0`
  (see [[Boot process|Boot-Process]]).
- Instead of `boot_app0.bin`, a blank otadata is written to `0xF000` so that the bootloader starts T-Boot.

## First start

The boot screen shows the installed version (e.g. `v0.1.1`).

On its first start T-Boot formats the `storage` partition and creates its folders. Then the dashboard appears with
two empty slots. Connect to a WiFi network under **Settings → WiFi** to use the online catalog.

## Updating T-Boot

Run `pio run -t upload` again. Installed slots and data are kept as long as the partition table does not change.
Coming from the old layout with 3 slots of 3.5 MB (before 2026-12-04), the switch erases the installed slots and
the contents of `storage`.
