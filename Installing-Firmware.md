# Installing firmware

Each slot holds 5 MB. T-Boot accepts plain app images and merged images (bootloader + partition table + app at
`0x10000`); for merged images only the app is written. Before overwriting an occupied slot, T-Boot asks.

## From the online catalog

1. Connect to WiFi (**Settings → WiFi**, with **WiFi on** switched on).
2. Open **Catalog** and pick a firmware.
3. On the detail page choose **Slot 1** or **Slot 2**.

T-Boot downloads the file straight into the slot and checks it against the sha256 from the catalog. If it does not
match, the image is discarded. TLS certificates are not verified; integrity relies on the sha256 alone.

Name, version and catalog id are stored with the slot. For an update, *Update* in the dashboard's slot menu opens
the matching catalog page; install into the same slot from there.

## From the SD card

1. Copy the `.bin` file to the SD card (any folder).
2. Open **SD**, click the file, choose **Install**, pick the slot.

## Over USB with esptool (no card reader)

```bash
esptool.py --chip esp32s3 write_flash 0x1A0000 firmware.bin   # slot 1
esptool.py --chip esp32s3 write_flash 0x6A0000 firmware.bin   # slot 2
```

Write only plain app images this way, no merged images.

## Name and version on the dashboard

For installs from the catalog, T-Boot shows the catalog's name and version. For SD and esptool installs it looks the
image up in the catalog by sha256; on a match it takes over name, version and catalog id as well. This happens at
startup, after every catalog download and after each install. Without a match T-Boot shows the project name from
the image (for Meshtastic that is "workspace").

## Important: the firmwares' own updates

Many firmwares come with their own OTA update (Meshtastic via app/BLE/WiFi, MeshCore, RNode). These updates switch to
the other OTA slot and can overwrite the second installed firmware. **Always install updates through T-Boot.**
