# Troubleshooting

**The T-Deck does not start any more after "Update T-Boot" in the web flasher.**
Until 2026-12-12 the page erased the whole flash. Run **Install T-Boot** in the
[web flasher](https://steitec.github.io/t-boot/), then install the firmwares again. Erased data cannot be recovered.

**T-Boot shows "Update over USB needed".**
Only `-update.bin` was flashed over 0.2.0 or older. Run **Update T-Boot** in the web flasher, see [[Installation]].

**"SD card needed" after the update to 0.3.0**
The stored data does not fit into the free part of the flash while it is moved. Insert an SD card and restart T-Boot;
nothing is deleted before.

**"Update failed" after a T-Boot update**
The new version did not start, T-Boot went back to the previous one. It keeps working; the version is offered again only
through **Settings → About → Check now**.

**The catalog stays empty, the status shows an HTTP error.**
Check the WiFi connection under **Settings**. The full error scrolls in the status line and is also printed on the
serial log (`[catalog] …`). A 404 means the catalog URL is wrong (`CATALOG_URL` in `include/config.h`).

**The catalog shows "WiFi is off".**
WiFi is switched off under **Settings → WiFi**. Press refresh and choose *Turn on*, or switch it on in the settings.

**The screen is dark and keys or touch do nothing.**
T-Boot is asleep (only with the T-Keyboard firmware). Click the trackball. The time is set under
**Settings → Power → Sleep after**.

**"Keyboard light" and "Sleep after" are missing in the settings.**
They need the [T-Keyboard firmware](https://github.com/steitec/t-keyboard) on the keyboard controller.

**The status bar shows `--:--` instead of the time.**
The clock is set over WiFi. Connect once after power-on.

**"SHA256 mismatch - image rejected"**
The download does not match the catalog. Try again; if it persists, the catalog entry is outdated.

**"Image is larger than the slot"**
The app does not fit into 5 MB. Merged images are fine as long as the app part fits.

**"Insert the SD card…" when starting a slot**
Switching slots needs the SD card to back up the data of the last firmware (see
[[Meshtastic and data|Meshtastic-and-Data]]). Insert the card, or start the last used slot.

**"No SD card found."**
Check that the card is seated and FAT-formatted, then press *Retry*.

**A firmware overwrote the other slot.**
Its own OTA update was used. Reinstall the overwritten firmware through T-Boot and update firmwares only via T-Boot.

**The dashboard shows "workspace" or another odd name.**
The slot was installed outside the catalog and does not match a catalog entry. Install it from the catalog, or
refresh the catalog if the image is in it. Up to 0.3.0 this can also be the rest of an interrupted
installation: delete the slot or install again.

**How do I get back to T-Boot from a firmware?**
Switch the device off and on. Firmwares using TBootApi can also call `tbootReturnToLauncher()`.

**Black screen and boot loop after building T-Boot yourself.**
Make sure `-D USE_FSPI_PORT=1` is in the build flags (see [[Development]]).
