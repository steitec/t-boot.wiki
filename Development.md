# Development

## Project layout

```
src/app/        App (flow), BootManager (slots + boot pointer), PowerSave (sleep, keyboard light), SelfState (places of T-Boot), Settings
src/ui/         UIManager, Theme (colours), DebugConsole, components/ (status bar, dialogs), screens/
src/net/        WiFiManager (connection, radio on/off), CatalogClient (JSON catalog + cache), UpdateCheck, UpdateSignature
src/storage/    LittleFSManager, SlotStorage (isolation), SpiffsVault (spiffs backups), StorageMigration
src/installer/  FirmwareInstaller (SD/HTTP(S) -> esp_ota_* into a slot), SelfUpdater (T-Boot into its other place)
src/hardware/   Display (ST7789 + LVGL), Input (GT911 touch, keyboard, trackball), Power
lib/TBootApi/   header for firmwares that cooperate with T-Boot
lib/SpiffsVaultPlan/  decision logic of the spiffs backups (pure C++, host tests)
lib/SdPathRules/      path rules of the SD card browser (pure C++, host tests)
lib/BatteryGauge/     battery percentage: discharge curve, smoothing, charge detection (pure C++, host tests)
lib/BootState/  records in tbstate, shared by the bootloader and T-Boot (host tests)
lib/UpdateInfo/ reads update.json, compares versions (host tests)
lib/StorageArchive/, lib/LfsReadOnly/  for moving the old storage partition
bootloader/     own bootloader (ESP-IDF 4.4.7) + ready image in prebuilt/
examples/slot-test/  small test firmware for the slots (uses TBootApi)
include/        config.h (pins, URLs, tunables), lv_conf.h
scripts/        flash adjustments, catalog_add.py, screenshot.py, sign_update.py, release scripts
```

## Versioning

[Semantic versioning](https://semver.org/) with git tags `vMAJOR.MINOR.PATCH`; changes are listed in
[CHANGELOG.md](https://github.com/steitec/t-boot/blob/main/CHANGELOG.md). `scripts/tboot_version.py` takes the
version from `git describe` at build time and writes it to a generated header:

| Build from | Version |
|---|---|
| tagged commit `v0.1.0` | `0.1.0` |
| 3 commits later | `0.1.0-3-gabc1234` |
| with uncommitted changes | `…-dirty` |
| no git / no tag | `0.0.0-dev` |

T-Boot shows the version on the boot screen, under Settings → About and in the serial log.

Making a release:

```bash
# update CHANGELOG.md, commit, then
git tag -a v0.3.0 -m "T-Boot 0.3.0"
git push origin v0.3.0
```

Release images: `scripts/make_release.sh v0.3.0` builds the tag in a temporary worktree and writes the images
(`-full`, `-update`, `-bootloader`, `-partitions`, `-bootstate`) and `SHA256SUMS` to `release-v0.3.0/`; then
`gh release create v0.3.0 release-v0.3.0/*.bin release-v0.3.0/SHA256SUMS --title "T-Boot 0.3.0" --notes-file …`.

Then `scripts/publish_web_flasher.sh v0.3.0 NOTES` updates the [web flasher](https://steitec.github.io/t-boot/)
(`gh-pages` branch, page in `web/`) and puts the signed `update.json` next to it. **From then on every T-Boot from 0.3.0
on offers this version.** `NOTES` is the text T-Boot shows before updating (plain ASCII, about four short lines). The
script asks for the passphrase of the signing key. With `RELEASE_DIR=… SITE_DIR=…` it builds the site without
publishing.

The signing key is described in [Boot process](Boot-Process#signing-key).

## TBootApi

`lib/TBootApi/src/TBootApi.h` is a header-only helper for firmwares that want to work with T-Boot:

- `tbootReturnToLauncher()` – jump back to T-Boot (e.g. on a hotkey).
- `tbootDataDir()` – private folder of the slot on the shared `storage` LittleFS (`/slotN`).
- `tbootNvsNamespace()` – private NVS namespace of the slot.
- `tbootActiveSlot()` – slot the firmware was started from (-1 = unknown).
- `tbootKbLightLevel()` – keyboard light level from T-Boot's settings (0 off … 3 high).
- `tbootSleepMinutes()` – sleep time from T-Boot's settings (0 = off, 1, 5, 10).

The last two are new in TBootApi 0.2.0, as are two more headers: `TBootKeyboard.h` (light levels, duties, idle check)
and `TBootKbLight.h` (detects the T-Keyboard firmware and sends the light and sleep commands; needs Arduino `Wire`).

`examples/slot-test` shows how to use it.

## Theme

All colours are defined in `src/ui/Theme.cpp`: a dark and a light palette with flat, muted accents (no gradients,
no shadows). Slot 1 is blue, slot 2 violet; catalog teal, SD amber, slots sage, settings grey.

## Serial console and screenshots

T-Boot reads commands from the USB serial port (`src/ui/DebugConsole.h`):

| Command | Effect |
|---|---|
| `shot` | sends the screen and the top layer as raw pixels |
| `show <id> [param]` | opens a screen (0 dashboard, 1 catalog, 2 details, 3 slots, 4 settings, 5 SD card) |
| `dialog` | opens a sample dialog |
| `refresh` | reloads the online catalog |
| `theme` | toggles dark/light for this session |
| `splash` | shows the boot screen (back with `show 0`) |
| `next [n]` / `prev [n]` | moves the focus n steps, like rolling the trackball |
| `enter` | clicks the focused element, like the trackball click |
| `esc` | Esc key (back) |
| `update` | looks for a T-Boot update, result in the serial log |
| `bat` | prints the battery readings (pin and battery voltage, smoothed voltage, percent, charging, USB) |

`scripts/screenshot.py` turns this into a PNG (needs pyserial, e.g. PlatformIO's Python):

```bash
~/.platformio/penv/bin/python scripts/screenshot.py catalog.png --show 1 --scale 2
```

The key commands drive the UI over USB, e.g. the install flow of catalog entry 14 into slot 2:

```bash
PY=~/.platformio/penv/bin/python
$PY scripts/screenshot.py details.png --cmd "show 2 14" --cmd next  # detail page, focus on "Slot 2"
$PY scripts/screenshot.py confirm.png --cmd enter --wait 1     # press it: overwrite dialog
```

Each key also counts as user activity, so it cancels the auto-boot countdown: sending a few `next` right after a
reset keeps T-Boot in the launcher. The key commands need T-Boot 0.1.4 or newer,
`bat` needs 0.2.0, `update` 0.3.0.

The serial log shows `[tboot] sleep` / `wake` and `[tboot] wifi on` / `wifi off`.

The screenshots in this wiki were made that way.

## Tests

The pure logic in `lib/` (spiffs backups, SD path rules, battery gauge, keyboard light and sleep timing, boot records, update description, storage archive) has host tests:

```bash
pio test -e native
```

## Notes

- TFT_eSPI on the ESP32-S3 with Arduino core 2.0.x needs `-D USE_FSPI_PORT`; otherwise the device crashes when
  the display starts (black screen, boot loop).
- The UI is in English because the built-in LVGL fonts have no umlauts.
- Battery: the voltage divider factor is `BAT_DIVIDER` in `include/config.h` (calibrate on battery with the voltages
  under Settings → About; with USB attached the ADC sees the USB supply), the discharge curve is in
  `lib/BatteryGauge/src/BatteryGauge.cpp`.
