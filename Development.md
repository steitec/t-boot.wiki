# Development

## Project layout

```
src/app/        App (flow), BootManager (slots + boot pointer), Settings
src/ui/         UIManager, Theme (colours), DebugConsole, components/ (status bar, dialogs), screens/
src/net/        WiFiManager, CatalogClient (JSON catalog + cache)
src/storage/    LittleFSManager, SlotStorage (isolation), SpiffsVault (spiffs backups)
src/installer/  FirmwareInstaller (SD/HTTP(S) -> esp_ota_* into a slot)
src/hardware/   Display (ST7789 + LVGL), Input (GT911 touch, keyboard, trackball), Power
lib/TBootApi/   header for firmwares that cooperate with T-Boot
lib/SpiffsVaultPlan/  decision logic of the spiffs backups (pure C++, host tests)
bootloader/     own bootloader (ESP-IDF 4.4.7) + ready image in prebuilt/
examples/slot-test/  small test firmware for the slots (uses TBootApi)
include/        config.h (pins, URLs, tunables), lv_conf.h
scripts/        flash adjustments, catalog_add.py, screenshot.py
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
git tag -a v0.2.0 -m "T-Boot 0.2.0"
git push origin v0.2.0
```

`scripts/make_release.sh v0.2.0` then builds the tag in a temporary worktree and writes the release images
(`-full.bin`, `-update.bin`, `SHA256SUMS`) to `release-v0.2.0/` for `gh release create`.

After the release, `scripts/publish_web_flasher.sh v0.2.0` puts the web flasher (`web/index.html` plus ESP Web Tools
manifests and the release images) on the `gh-pages` branch, served at https://steitec.github.io/t-boot/.

## TBootApi

`lib/TBootApi/src/TBootApi.h` is a header-only helper for firmwares that want to work with T-Boot:

- `tbootReturnToLauncher()` – jump back to T-Boot (e.g. on a hotkey).
- `tbootDataDir()` – private folder of the slot on the shared `storage` LittleFS (`/slotN`).
- `tbootNvsNamespace()` – private NVS namespace of the slot.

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

`scripts/screenshot.py` turns this into a PNG (needs pyserial, e.g. PlatformIO's Python):

```bash
~/.platformio/penv/bin/python scripts/screenshot.py catalog.png --show 1 --scale 2
```

The screenshots in this wiki were made that way.

## Tests

The decision logic of the spiffs backups has host tests:

```bash
pio test -e native
```

## Notes

- TFT_eSPI on the ESP32-S3 with Arduino core 2.0.x needs `-D USE_FSPI_PORT`; otherwise the device crashes when
  the display starts (black screen, boot loop).
- The UI is in English because the built-in LVGL fonts have no umlauts.
