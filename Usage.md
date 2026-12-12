# Usage

T-Boot works with touch, keyboard and trackball:

- **Trackball:** up/left = previous element, down/right = next, click = Enter.
- **Keyboard** for text input (search, WiFi password); Enter confirms.
- **Touch:** tap starts or opens, long press opens menus.

The status bar at the top always shows the time (via NTP once WiFi is connected), WiFi status and battery level.

The T-Deck has no fuel gauge, so the battery level is estimated from the voltage along a LiPo discharge curve and
smoothed over about 12 seconds; it goes down freely but only goes up by 3 points or more. While charging the status
bar shows only the charge symbol, because the charger raises the voltage. Charging is detected when a computer is
attached by USB, or with a plain USB charger once the battery is above full voltage.

## Dashboard

<img src="images/dashboard.png" alt="Dashboard" width="320">

- The two tiles are the firmware slots, each with its own colour (slot 1 blue, slot 2 violet). They show name and
  version; for firmwares from the catalog, the catalog's name and version.
- **Tap / click** starts the firmware; on an empty slot it opens the catalog.
- **Long press** opens the slot menu: *Start*, *Update*, *Delete*, *Info*.
- At the bottom: **Catalog**, **SD**, **Slots** and the **settings** (gear).

## Boot screen

<img src="images/splash.png" alt="Boot screen" width="320">

Shown right after power-on, with the T-Boot version at the bottom. Hold a key now to stay in the launcher; the hint
then changes to "Key detected - staying in launcher". If a slot has to be backed up (see
[[Meshtastic and data|Meshtastic-and-Data]]), the hint changes to "Saving data of slot N...".

## Auto-boot

<img src="images/autoboot.png" alt="Auto-boot" width="320">

After power-on T-Boot counts down and then starts the last used firmware. A key, a touch or *Stay in T-Boot*
cancels. Holding a key while powering on goes straight to the dashboard. Auto-boot and the delay (3–20 s) can be
changed in the settings.

## Catalog

<img src="images/catalog.png" alt="Catalog" width="320">

The online catalog lists the available firmwares with version, size and category. At the top there is a search
field, a category filter and the refresh button, followed by the status (e.g. "15 firmwares", "WiFi is off" or an
error message).
The catalog is cached, so it is also visible without WiFi.

<img src="images/details.png" alt="Details" width="320">

The detail page shows description and changelog. The **Slot 1** / **Slot 2** buttons install the firmware into that
slot; if the same firmware is already in a slot, its button shows an update icon. See
[[Installing firmware|Installing-Firmware]] and [[Online catalog|Online-Catalog]].

## SD card

<img src="images/sdcard.png" alt="SD card" width="320">

A file browser for the SD card. It shows all folders and files, files with their size. Click a folder to open it;
`..` goes up. A folder holding more than 200 entries shows the first 200 and "... and N more".

Click a file, or long-press any file or folder, to open its menu:

<img src="images/sdmenu.png" alt="SD card menu" width="320">

- **Install** (`.bin` files only) – pick the target slot, see [[Installing firmware|Installing-Firmware]]
- **Move** – remembers the entry. Open the target folder and choose **Paste … here** at the top, or **Cancel move**.
  Moving is a rename on the card, so even large folders move at once. T-Boot refuses to move a folder into itself
  or onto an existing name.
- **Delete** – asks first ("Delete /maps/old and everything in it?", *Cancel* is preselected). Folders are deleted
  with everything in them; a counter shows the progress. Large map folders can take several minutes.

The `/tboot` folder holds the slot backups (see [[Meshtastic and data|Meshtastic-and-Data]]) and is protected: a
long press there only shows "Protected", and nothing can be moved into it.

## Slots

<img src="images/slots.png" alt="Slots" width="320">

Overview of both slots with used flash, size of the private data and actions:

- **Start** – start the firmware
- **Replace** / **Install** – new firmware from the catalog or SD card
- **Trash** – delete the slot, optionally with its private data
- **Data** – delete only the slot's private data

The top right shows how much of the `storage` partition is used.

<img src="images/dialog.png" alt="Dialog" width="320">

T-Boot asks before deleting anything.

## Settings

<img src="images/settings.png" alt="Settings" width="320">

- **WiFi:** **WiFi on** switches WiFi on or off, see [WiFi and battery](#wifi-and-battery); scan and connect
  (password via the keyboard), forget the network.
- **Boot:** auto-boot on/off, delay.
- **Display:** dark or light theme; **Keyboard light** Off / Low / Medium / High (only with the T-Keyboard firmware).
- **Power:** **Sleep after** Off / 1 / 5 / 10 min (only with the T-Keyboard firmware), see [Sleep](#sleep).
- **Storage:** usage of `storage`, *Format storage* (deletes all slot data, the catalog cache, the `spiffs`
  partition and its backups on the SD card).
- **About:** version, memory, battery voltage, **Check for updates**, *Check now*, *Reboot*; see
  [T-Boot updates](#t-boot-updates).

<img src="images/light.png" alt="Light theme" width="320">

### WiFi and battery

T-Boot uses WiFi only for the catalog, downloads, its own updates and to set the clock. With **WiFi on** switched off (default: on)
the radio stays off, which saves battery. The stored network is kept, and T-Boot reconnects when WiFi is switched on
again.

- The catalog then shows "WiFi is off". Refreshing or installing asks "Turn WiFi on?"; after *Turn on* T-Boot
  connects and refreshes the list. To install, press the slot button again once WiFi is connected.
- Without a WiFi connection since power-on the status bar shows `--:--` instead of the time.
- The switch applies to T-Boot only. Installed firmwares control WiFi themselves.

### T-Boot updates

When WiFi is connected, T-Boot looks for a new version of itself once per start. If there is one, a button appears
below the tiles (with auto-boot, the countdown screen mentions it too):

<img src="images/update-hint.png" alt="Update available" width="320">

It shows what is new. *Update* installs it, *Later* hides the button until the next start.

<img src="images/update-dialog.png" alt="Update dialog" width="320">

<img src="images/update-progress.png" alt="Update in progress" width="320">

The download takes about 20 seconds, then T-Boot restarts and reports the result. Installed firmwares, their data and
the settings are not changed.

<img src="images/update-done.png" alt="Update finished" width="320">

- The new version is written next to the running one. If the download fails, T-Boot stays on the old version.
- If the new version does not start three times in a row, T-Boot goes back to the old one and reports "Update failed".
  That version is then offered only through *Check now*.
- Only signed updates are installed. T-Boot sends no data about the device.
- **Check for updates** (Settings → About, default: on) turns the automatic search off; *Check now* always works.

<img src="images/update-settings.png" alt="Update settings" width="320">

### Sleep

Sleep and the keyboard light need the [T-Keyboard firmware](https://github.com/steitec/t-keyboard) on the keyboard
controller. T-Boot detects it at start; with the original keyboard firmware both settings are hidden and T-Boot does
not sleep.

- After the chosen time without input (default: 5 min) the display, the keyboard light and WiFi go off. A running
  catalog download finishes first.
- **Only a trackball click wakes the T-Deck**, and it does nothing else. Keys, rolling and touch are ignored while
  asleep. WiFi reconnects after waking.
- T-Boot does not sleep while a firmware is being installed.
- ALT+B still switches the keyboard light until the next wake.
- Firmwares can read both settings through [TBootApi](Development#tbootapi). t-64 and t-SSH will follow them from
  their next release (after t-64 0.3.0 and t-SSH 0.1.1).
