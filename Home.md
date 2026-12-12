# T-Boot

T-Boot is a launcher for the **LilyGO T-Deck** and **T-Deck Plus**. It keeps two firmwares in flash at the same time,
starts them at the push of a button and installs new ones from an online catalog or the SD card. Unmodified
firmwares such as Meshtastic run in it, and their data is kept separately per slot.

<img src="images/dashboard.png" alt="Dashboard" width="320">

## Features

- **Two firmware slots** of 5 MB each, started with a tap or a trackball click.
- **Online catalog** with Meshtastic, MeshCore, RNode, Bruce and more; downloads are verified by sha256.
- **Install from the SD card** (app images and merged images).
- **Auto-boot:** after power-on the last used firmware starts; any key cancels.
- **Data per slot:** the `spiffs` partition (e.g. Meshtastic settings) is backed up to SD and restored when
  switching slots.
- **Saves battery:** WiFi can be switched off; with the [T-Keyboard firmware](https://github.com/steitec/t-keyboard)
  the T-Deck also sleeps when idle and the keyboard light is adjustable.
- **Updates itself** over WiFi: signed, and with a way back if a new version does not start.
- **Own bootloader:** power-on always leads to T-Boot; restarts of a firmware stay in that firmware.

## Pages

- **[Web flasher](https://steitec.github.io/t-boot/)** – install T-Boot from the browser
- [[Installation]] – web flasher, release images, building and flashing
- [[Usage]] – dashboard, catalog, SD card, slots, settings
- [[Installing firmware|Installing-Firmware]] – from the catalog, from SD, over USB
- [[Online catalog|Online-Catalog]] – included firmwares, adding your own
- [[Meshtastic and data|Meshtastic-and-Data]] – Meshtastic in T-Boot, data backups
- [[Boot process|Boot-Process]] – bootloader, auto-boot, returning to T-Boot, updates of T-Boot
- [[Partitions and storage|Partitions-and-Storage]]
- [[Development]] – project layout, TBootApi, screenshots, tests
- [[Troubleshooting]]
- [[Changelog]] – all versions and their changes
