# Partitions and storage

## Partition table (16 MB)

| Partition | Offset | Size | Contents |
|---|---|---|---|
| nvs | 0x9000 | 24 KB | system NVS (WiFi, settings, slot metadata) |
| otadata | 0xF000 | 8 KB | boot pointer |
| factory | 0x20000 | 1.5 MB | T-Boot |
| ota_0 / ota_1 | 0x1A0000 / 0x6A0000 | 5 MB each | firmware slots 1–2 |
| spiffs | 0xBA0000 | 1 MB | LittleFS of the running firmware (e.g. Meshtastic), see [[Meshtastic and data|Meshtastic-and-Data]] |
| storage | 0xCA0000 | ~3.4 MB | LittleFS: `/system`, `/slot0..1`, `/shared` |

The subtype of `storage` is `spiffs` (as the Arduino LittleFS driver expects); its label is `storage`.

## Data isolation

- LittleFS folder `/slotN` per slot, `/shared` for shared data.
- NVS namespace `nvs_slotN` per slot (erased together with the slot's data).
- Before a start, T-Boot writes the active slot to NVS (`tboot/active`) and to `/system/active_slot`.

This only works for firmwares that cooperate (see [TBootApi](Development#tbootapi)). Unmodified firmwares keep
using the default NVS and their own filesystem; for `spiffs` T-Boot backs up and restores the data per slot.
Fully transparent isolation of NVS without changes to the firmware is not implemented.
