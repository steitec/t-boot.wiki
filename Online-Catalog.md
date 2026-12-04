# Online catalog

The catalog lives in the public repository [steitec/t-boot-catalog](https://github.com/steitec/t-boot-catalog).
T-Boot loads `catalog.json` from
`https://raw.githubusercontent.com/steitec/t-boot-catalog/main/catalog.json` (`CATALOG_URL` in `include/config.h`).

## Included firmwares

| Firmware | Category | Notes |
|---|---|---|
| Meshtastic (MUI) | Meshtastic | graphical UI; tested on the T-Deck Plus |
| Meshtastic (text UI) | Meshtastic | classic text screens |
| MeshCore Companion (BLE) | MeshCore | radio for the MeshCore app over Bluetooth |
| MeshCore Companion (USB) | MeshCore | radio for the MeshCore app over USB |
| MeshCore Repeater | MeshCore | turns the T-Deck into a repeater |
| Saitama | MeshCore | standalone MeshCore messenger, built for the T-Deck Plus |
| CAIRN | MeshCore | MeshCore with touch UI, built for the T-Deck Plus; binaries only |
| RNode | Reticulum | Reticulum radio modem; its web console does not fit the 1 MB partition and is missing |
| Bruce | Tools | multi-tool for WiFi, BLE, IR, RF; tested on the T-Deck Plus |

The images are unmodified builds of their projects and keep their licenses. Where a project publishes a ready
`.bin` for the T-Deck, the catalog links it directly; images that only ship inside ZIP archives (Meshtastic, RNode)
are hosted as release assets of the catalog repository, with a link to their source code.

Not in the catalog because they do not fit: Tactility (needs its own FAT partitions), ESP32 Marauder (no T-Deck
build), bmorcelli's Launcher (a launcher itself).

## Format

```json
{
  "version": 1,
  "firmwares": [
    {
      "id": "meshtastic-mui",
      "name": "Meshtastic (MUI)",
      "category": "Meshtastic",
      "description": "Off-grid LoRa mesh messenger with touch UI.",
      "version": "2.8.3",
      "size": 4044064,
      "url": "https://github.com/steitec/t-boot-catalog/releases/download/meshtastic-mui-2.8.3/firmware-t-deck-tft-2.8.3.65961e2.bin",
      "sha256": "6c2bd340…",
      "changelog": "Upstream release v2.8.3.65961e2"
    }
  ]
}
```

- `id` stays the same across versions; T-Boot uses it to find updates.
- `sha256` is the checksum of the whole file. Without it the detail page shows a warning.
- `size` in bytes; T-Boot also uses it to recognise installed slots (see [[Installing firmware|Installing-Firmware]]).

## Adding entries

`scripts/catalog_add.py` in the T-Boot repository maintains the catalog. It needs a local clone of the catalog
(default `~/t-boot-catalog`) and the GitHub CLI `gh` with write access.

```bash
scripts/catalog_add.py firmware.bin --id meshtastic-mui --name "Meshtastic (MUI)" --category Meshtastic \
    --version 2.8.3 --license GPL-3.0 --source https://github.com/meshtastic/firmware/tree/v2.8.3.65961e2
```

The script checks the image (first byte `0xE9`), uploads it as a release asset, writes size and sha256 into
`catalog.json`, commits and pushes. An entry with the same `--id` is replaced. `--url <URL>` links an image that is
already hosted instead of uploading it. For GPL firmware always pass `--source`.

To use your own catalog, change `CATALOG_URL` in `include/config.h` and rebuild T-Boot.
