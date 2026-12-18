# Installation

## Requirements

- LilyGO T-Deck or T-Deck Plus (ESP32-S3, 16 MB flash, 8 MB PSRAM)
- [PlatformIO](https://platformio.org/) (platform `espressif32@6.9.0`, Arduino core 2.0.17)
- a USB cable

PlatformIO fetches the libraries (LVGL 9.2, TFT_eSPI, ArduinoJson 7) itself.

## Web flasher (easiest)

Open **[steitec.github.io/t-boot](https://steitec.github.io/t-boot/)** in Chrome, Edge or Firefox (151 or newer) on a desktop computer,
connect the T-Deck by USB and click **Install T-Boot** (first install) or **Update T-Boot** (keeps everything).
In the window that opens, the button is called "Install T-Boot" for an update too.
**At "Erase device" leave the box unticked**; ticking it deletes all firmwares and data.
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
| `t-boot-<version>-bootloader.bin` | update of an installed T-Boot | `0x0` |
| `t-boot-<version>-partitions.bin` | update | `0x8000` |
| `t-boot-<version>-bootstate.bin` | update | `0x12000` |
| `t-boot-<version>-update.bin` | update | `0x20000` |

```bash
esptool.py --chip esp32s3 write_flash 0x0 t-boot-<version>-full.bin
esptool.py --chip esp32s3 write_flash 0x0 t-boot-<version>-bootloader.bin 0x8000 t-boot-<version>-partitions.bin \
    0x12000 t-boot-<version>-bootstate.bin 0x20000 t-boot-<version>-update.bin
```

The full image erases the NVS (WiFi credentials, T-Boot settings) but leaves installed slots alone. The update keeps
everything; always write all four files.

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
- A blank sector at `0x12000` makes it start the T-Boot just flashed, even if the other place was active.

## First start

The boot screen shows the installed version (e.g. `v0.3.0`).

On its first start T-Boot formats the `storage` partition and creates its folders. Then the dashboard appears with
two empty slots. Connect to a WiFi network under **Settings → WiFi** to use the online catalog.

## Updating T-Boot

Since 0.3.0 T-Boot updates itself over WiFi, see [T-Boot updates](Usage#t-boot-updates).

**From 0.2.0 or older** one update over USB is needed: **Update T-Boot** in the web flasher, esptool with the four files
above, or `pio run -t upload`. WiFi, settings, installed slots and their data are kept. The first start moves the stored
data and takes a little longer; do not switch off. If T-Boot asks for an SD card, insert one and restart.

Going back to 0.2.0 is only possible with its `-full.bin`; WiFi, settings and the data in `storage` are lost.

Coming from the old layout with 3 slots of 3.5 MB (before 2026-12-04), the switch erases the installed slots and
the contents of `storage`.
