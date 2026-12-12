# Boot process

T-Boot ships its own second-stage bootloader (`bootloader/`, ESP-IDF v4.4.7). It decides by reset reason:

| Event | Starts |
|---|---|
| Power-on, brown-out, USB reset (hard reset) | **T-Boot** |
| `esp_restart()`, crash, watchdog, wake from deep sleep (soft reset) | the slot in otadata |

This means:

- After power-on T-Boot always starts. With auto-boot (default: on) the last used firmware starts after the
  countdown; a key or touch cancels and shows the dashboard.
- T-Boot starts a slot by setting otadata and restarting.
- A started firmware survives its own restarts and crashes without being modified.
- T-Boot resets otadata when it starts, so a restart from T-Boot lands in T-Boot again.
- `tbootReturnToLauncher()` ([TBootApi](Development#tbootapi)) jumps from a firmware straight back.
- With USB connected, the power switch reports reset reason `0x15` (USB) instead of `0x01`; both count as hard.

## Updates of T-Boot

T-Boot exists twice in flash, place 1 (`factory`) and place 2 (`tboot2`). One is active, the other one is the reserve.

1. **Check:** once per start, as soon as WiFi is connected, T-Boot loads `https://steitec.github.io/t-boot/update.json`
   (version, size, sha256, URL, notes, signature). No data about the device is sent. Settings → About has a switch for
   this and *Check now*. A found update is kept in `/system/update.json`, because with auto-boot T-Boot often runs only
   for a few seconds.
2. **Signature:** ECDSA P-256 over layout, version, size and sha256. The public key is in `include/update_key.h`. Only
   newer releases are offered; with another partition layout T-Boot refers to the web flasher.
3. **Install:** the image is written to the inactive place, its first sector last. sha256 and image format are checked.
   If anything fails, T-Boot copies itself into that place, so that there is a reserve again. If the power fails while
   place 1 is being written, the next start repairs it, because `tbootReturnToLauncher()` relies on place 1.
4. **Trial:** T-Boot appends a "trial" record to `tbstate` and restarts. The bootloader counts the attempts. The new
   T-Boot confirms itself after its main loop has run for 3 seconds, or before it starts a slot. After three attempts
   without confirmation, or if the image is damaged, the bootloader returns to the other place.

The slots are not touched. The place's partition has the subtype `test`, so that the OTA functions of other firmwares
do not write to it.

### Signing key

`scripts/sign_update.py new-key` creates the key once: the private key, protected with a passphrase, in
`~/.config/t-boot/update-key.pem`, the public key in `include/update_key.h`. The private key never belongs into the
repository, a GitHub secret or a log. If it is lost or stolen, every device needs one update over USB with a new key.

For tests use an own key and server: `TBOOT_UPDATE_KEY` and `TBOOT_UPDATE_URL` can be set as build flags.

## Building the bootloader

The ready image is `bootloader/prebuilt/tboot_bootloader.bin`; `pio run -t upload` writes it to `0x0`. Rebuild it
only after changes in `bootloader/`:

```bash
git clone --depth 1 -b v4.4.7 https://github.com/espressif/esp-idf.git ~/esp/esp-idf-v4.4.7
git -C ~/esp/esp-idf-v4.4.7 submodule update --init --depth 1
python3 -m venv ~/esp/venv-idf44
~/esp/venv-idf44/bin/pip install kconfiglib==13.7.1 future pyparsing==2.3.1 bitstring pyserial reedsolo ecdsa cryptography
IDF_PATH=~/esp/esp-idf-v4.4.7 TBOOT_PYTHON=~/esp/venv-idf44/bin/python bootloader/build.sh
```

The compiler comes from PlatformIO (`toolchain-xtensa-esp32s3`, esp-2021r2-patch5, the version IDF 4.4 expects).
