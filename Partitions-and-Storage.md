# Partitions and storage

## Partition table (16 MB)

| Partition | Offset | Size | Contents |
|---|---|---|---|
| – | 0x9000 | 24 KB | NVS up to 0.2.0; no longer used, left untouched |
| otadata | 0xF000 | 8 KB | boot pointer |
| phy_init | 0x11000 | 4 KB | radio calibration |
| tbstate | 0x12000 | 8 KB | records of the bootloader and T-Boot: active place, finished moves |
| nvs | 0x14000 | 48 KB | system NVS (WiFi, settings, slot metadata) |
| factory | 0x20000 | 1.5 MB | T-Boot, place 1 |
| ota_0/1 | 0x1A0000 / 0x6A0000 | 5 MB each | firmware slots 1–2 |
| spiffs | 0xBA0000 | 1 MB | LittleFS of the running firmware (e.g. Meshtastic), see [[Meshtastic and data|Meshtastic-and-Data]] |
| storage | 0xCA0000 | ~1.9 MB | LittleFS: `/system`, `/slot0..1`, `/shared` |
| tboot2 | 0xE80000 | 1.5 MB | T-Boot, place 2 |

This is layout 2, since 0.3.0. Up to 0.2.0 the NVS had 24 KB at `0x9000` and `storage` 3.4 MB; there was no second
place. The first start after the update moves both:

- The bootloader copies the old NVS to `0x14000` and records it.
- T-Boot reads the old `storage` (read-only LittleFS, `lib/LfsReadOnly`), packs the files into an archive
  (`lib/StorageArchive`) in the free part of the flash or on the SD card, formats the smaller partition and unpacks.
  If the power fails, the next start continues. Files that no longer fit are named in a message, and the complete
  old contents are then on the SD card.

The subtype of `storage` is `spiffs` (as the Arduino LittleFS driver expects); its label is `storage`.

## Data isolation

- LittleFS folder `/slotN` per slot, `/shared` for shared data.
- NVS namespace `nvs_slotN` per slot (erased together with the slot's data).
- Before a start, T-Boot writes the active slot to NVS (`tboot/active`) and to `/system/active_slot`.

This only works for firmwares that cooperate (see [TBootApi](Development#tbootapi)). Unmodified firmwares keep
using the default NVS and their own filesystem; for `spiffs` T-Boot backs up and restores the data per slot.
Fully transparent isolation of NVS without changes to the firmware is not implemented.
