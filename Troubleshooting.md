# Troubleshooting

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
refresh the catalog if the image is in it.

**How do I get back to T-Boot from a firmware?**
Switch the device off and on. Firmwares using TBootApi can also call `tbootReturnToLauncher()`.

**Black screen and boot loop after building T-Boot yourself.**
Make sure `-D USE_FSPI_PORT=1` is in the build flags (see [[Development]]).
