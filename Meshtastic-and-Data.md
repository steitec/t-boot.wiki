# Meshtastic and data

The official Meshtastic firmware runs unmodified in T-Boot, including the graphical MUI.

## Installation

The easiest way is the [[Online catalog|Online-Catalog]] (*Meshtastic (MUI)* or *Meshtastic (text UI)*). By hand:

1. Download `firmware-esp32s3-<version>.zip` from
   [meshtastic/firmware/releases](https://github.com/meshtastic/firmware/releases).
2. Copy `firmware-t-deck-tft-<version>.bin` (MUI) or `firmware-t-deck-<version>.bin` (text UI) from it to the SD
   card (`.factory.bin` works too).
3. In T-Boot open **SD**, pick the file and install it into a slot.

## Data in `spiffs` and backups on SD

Meshtastic and many other firmwares keep their data in the LittleFS of the `spiffs` partition. There is only one;
it always belongs to the slot that ran last. T-Boot keeps the data separate per slot:

- At power-on T-Boot backs up the contents to `/tboot/spiffs/slotN.bin` on the SD card if the slot ran since the
  last backup ("Saving data of slot N...", about 3.6 s for 1 MB).
- When another slot starts, T-Boot restores that slot's backup or empties the partition.
- Without an SD card a switch is only possible if nothing gets lost; otherwise "Insert the SD card…" appears. The
  last used slot always starts.
- T-Boot keeps this state in `/system/spiffs_vault` (partition `storage`), not in NVS. Data whose slot cannot be
  determined is saved as `orphan.bin` on the SD card.
- The SD card browser protects `/tboot`: the backups cannot be moved or deleted from T-Boot. A PC or another
  firmware can still change them.
- *Data* also deletes the slot's backup; *Format storage* erases `spiffs` and all backups.

## Limitations

- Do not use Meshtastic's own update (app, BLE, WiFi): it switches to `ota_1` and overwrites slot 2. Install new
  versions through T-Boot; the data is kept.
- Meshtastic's factory reset erases the whole NVS, including T-Boot's WiFi credentials and settings.
- The LittleFS image from the release (`littlefs-t-deck-tft-…bin`) is not installed; MUI runs without it.
- Back to T-Boot: switch the device off and on.

## Other firmwares

The same mechanism applies to every firmware that uses `spiffs` (MeshCore, Saitama, CAIRN, Bruce, RNode). Firmwares
that expect more than 1 MB (Bruce expects 11 MB) have to live with the smaller partition; Bruce keeps most of its
files on the SD card anyway.
