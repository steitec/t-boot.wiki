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
