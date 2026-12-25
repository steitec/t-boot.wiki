# Online catalog

The catalog lives in the public repository [steitec/t-boot-catalog](https://github.com/steitec/t-boot-catalog).
T-Boot loads `catalog.json` from
`https://raw.githubusercontent.com/steitec/t-boot-catalog/main/catalog.json` (`CATALOG_URL` in `include/config.h`).

## Included firmwares

This list is generated from `catalog.json` by a GitHub Action (`.github/workflows/wiki-catalog.yml`);
edits between the markers are overwritten.

<!-- CATALOG:BEGIN -->
| Firmware | Version | Size | Category | Description |
|---|---|---|---|---|
| [MeshCom](https://github.com/icssw-org/MeshCom-Firmware) | 4.41a.12.24 | 2.4 MB | Ham Radio | Text messages and positions over LoRa for radio amateurs. Needs a call sign and a 433 MHz T-Deck Plus. |
| [CAIRN](https://github.com/cvhviz/CAIRN) | 142 | 4.2 MB | MeshCore | MeshCore companion with touch UI, works with the MeshCore apps. Built for the T-Deck Plus. |
| [MCLite](https://github.com/laserir/MCLite) | 0.4.7 | 2.6 MB | MeshCore | Lightweight MeshCore messenger, set up with one config.json on the SD card. Built for the T-Deck Plus. |
| [MeshCore Companion (BLE)](https://github.com/meshcore-dev/MeshCore) | 1.19.0 | 1.2 MB | MeshCore | MeshCore radio for the MeshCore phone app over Bluetooth. |
| [MeshCore Companion (USB)](https://github.com/meshcore-dev/MeshCore) | 1.19.0 | 643 KB | MeshCore | MeshCore radio for the MeshCore app over USB serial. |
| [MeshCore Repeater](https://github.com/meshcore-dev/MeshCore) | 1.19.0 | 1.1 MB | MeshCore | Turns the T-Deck into a MeshCore repeater. |
| [MeshCoreTerm](https://github.com/dabeani/meshcoreterm) | 0.9.16 | 3.2 MB | MeshCore | Retro terminal-style MeshCore messenger with offline maps and a WebUI. Built for the T-Deck Plus. |
| [Saitama](https://github.com/868meshbot/Saitama) | 1.6.7 | 2.6 MB | MeshCore | Standalone MeshCore messenger with keyboard UI. Built for the T-Deck Plus. |
| [SigurdOS](https://github.com/hermes-gadget/SigurdOS-tdeck) | 1.0.0 | 2.7 MB | MeshCore | Standalone MeshCore messenger with a touch launcher UI (beta). |
| [Wadamesh](https://github.com/ALLFATHER-BV/wadamesh) | beta_112 | 3.7 MB | MeshCore | MeshCore messenger with touch UI, maps from SD card or WiFi, and Lua apps. |
| [Meshtastic (MUI)](https://github.com/meshtastic/firmware) | 2.8.4 | 3.9 MB | Meshtastic | Off-grid LoRa mesh messenger with touch UI. |
| [Meshtastic (text UI)](https://github.com/meshtastic/firmware) | 2.8.4 | 2.3 MB | Meshtastic | Off-grid LoRa mesh messenger, classic text screens. |
| [RNode](https://github.com/markqvist/RNode_Firmware) | 1.86 | 1.3 MB | Reticulum | Reticulum LoRa modem (RNode) with status display. |
| [Pisces Moon OS](https://github.com/FluidFortune/pisces-moon-os) | 1.2.0 | 1.7 MB | System | About 50 apps: radio tools, media, games. Logs WiFi and Bluetooth devices nearby all the time. Built for the T-Deck Plus. |
| [Tactility](https://github.com/TactilityProject/Tactility) | 0.8.0 | 4.1 MB | System | Operating system with touch UI. Games and apps (Breakout, Snake, Doom and more) from its App Hub over WiFi. Built for the T-Deck Plus. |
| [Bruce](https://github.com/pr3y/Bruce) | 1.17 | 4.4 MB | Tools | Multi-tool for WiFi, BLE, IR, RF and more. |
| [GhostESP](https://github.com/GhostESP-Revival/GhostESP) | 2.2.2 | 3.7 MB | Tools | WiFi and Bluetooth analysis, captures for Wireshark, wardriving and apps. Only for networks you own or may test. |
| [Lilyshark](https://github.com/maxmoneycash/lilyshark) | 0.1.0-alpha.7 | 823 KB | Tools | LoRa analyzer for Meshtastic, MeshCore and RNode traffic, with captures on the SD card (alpha). Starts with a US profile: choose yours first. |
| [t-64 (C64 Emulator)](https://github.com/steitec/t-64) | 0.3.0 | 887 KB | Tools | Commodore 64 emulator: keyboard, trackball joystick, .d64 games, .crt cartridges and .t64 tapes from /c64/ on the SD card, sound. |
| [t-NES (NES Emulator)](https://github.com/steitec/t-nes) | 0.2.0 | 1.1 MB | Tools | NES emulator: keyboard as gamepad (needs the T-Keyboard firmware), .nes games from /nes/ on the SD card, battery saves and 4 save states per game, sound. |
| [t-SSH (SSH Terminal)](https://github.com/steitec/t-ssh) | 0.1.1 | 1.4 MB | Tools | SSH client like JuiceSSH: saved connections with favorites, special key bar, xterm-256color, six font sizes. |
| [t-router (WiFi Router)](https://github.com/steitec/t-router) | 0.2.0 | 1.4 MB | Tools | WiFi router with free VPN for public WiFi (no account), kill switch, QR code, fixed IPs and port forwards. All set up on the T-Deck. |
<!-- CATALOG:END -->

The images are unmodified builds of their projects and keep their licenses. Where a project publishes a ready
`.bin` for the T-Deck, the catalog links it directly; images that only ship inside ZIP archives (Meshtastic, RNode)
are hosted as release assets of the catalog repository, with a link to their source code. RNode's web console does
not fit the 1 MB partition and is missing.

Not in the catalog because they do not fit: ESP32 Marauder (no T-Deck build), bmorcelli's Launcher (a launcher
itself).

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
