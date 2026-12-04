# Usage

T-Boot works with touch, keyboard and trackball:

- **Trackball:** up/left = previous element, down/right = next, click = Enter.
- **Keyboard** for text input (search, WiFi password); Enter confirms.
- **Touch:** tap starts or opens, long press opens menus.

The status bar at the top always shows the time (via NTP once WiFi is connected), WiFi status and battery level.

## Dashboard

![Dashboard](images/dashboard.png)

- The two tiles are the firmware slots, each with its own colour (slot 1 blue, slot 2 violet). They show name and
  version; for firmwares from the catalog, the catalog's name and version.
- **Tap / click** starts the firmware; on an empty slot it opens the catalog.
- **Long press** opens the slot menu: *Start*, *Update*, *Delete*, *Info*.
- At the bottom: **Catalog**, **SD**, **Slots** and the **settings** (gear).

## Boot screen

![Boot screen](images/splash.png)

Shown right after power-on, with the T-Boot version at the bottom. Hold a key now to stay in the launcher. If a slot
has to be backed up (see [[Meshtastic and data|Meshtastic-and-Data]]), the hint changes to "Saving data of slot N...".

## Auto-boot

![Auto-boot](images/autoboot.png)

After power-on T-Boot counts down and then starts the last used firmware. A key, a touch or *Stay in T-Boot*
cancels. Holding a key while powering on goes straight to the dashboard. Auto-boot and the delay (3–20 s) can be
changed in the settings.

## Catalog

![Catalog](images/catalog.png)

The online catalog lists the available firmwares with version, size and category. At the top there is a search
field, a category filter and the refresh button, followed by the status (e.g. "9 firmwares" or an error message).
The catalog is cached, so it is also visible without WiFi.

![Details](images/details.png)

The detail page shows description and changelog. The **Slot 1** / **Slot 2** buttons install the firmware into that
slot; if the same firmware is already in a slot, its button shows an update icon. See
[[Installing firmware|Installing-Firmware]] and [[Online catalog|Online-Catalog]].

## SD card

![SD card](images/sdcard.png)

A file browser for the SD card that shows only folders and `.bin` files. Pick a file, then the target slot.

## Slots

![Slots](images/slots.png)

Overview of both slots with used flash, size of the private data and actions:

- **Start** – start the firmware
- **Replace** / **Install** – new firmware from the catalog or SD card
- **Trash** – delete the slot, optionally with its private data
- **Data** – delete only the slot's private data

The top right shows how much of the `storage` partition is used.

![Dialog](images/dialog.png)

T-Boot asks before deleting anything.

## Settings

![Settings](images/settings.png)

- **WiFi:** scan and connect (password via the keyboard), forget the network.
- **Boot:** auto-boot on/off, delay.
- **Display:** dark or light theme.
- **Storage:** usage of `storage`, *Format storage* (deletes all slot data, the catalog cache, the `spiffs`
  partition and its backups on the SD card).
- **About:** version, memory, *Reboot*.

![Light theme](images/light.png)
