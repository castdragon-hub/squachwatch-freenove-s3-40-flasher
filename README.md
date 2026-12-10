# SquachWatch Flasher — Freenove ESP32-S3 4.0" (FNK0104S)

A one-page web flasher (ESP Web Tools) that installs the **SquachWatch-CYD**
`freenove-s3-40` build onto a **Freenove ESP32-S3 Display 4.0" (FNK0104S)** — a
320×480 ST7796 panel with FT6336 capacitive touch.

**Live flasher:** https://castdragon-hub.github.io/squachwatch-freenove-s3-40-flasher/

## ⚠️ Board-specific

This build is **only** for the FNK0104S 4.0" board. ESP Web Tools verifies the
chip family (ESP32-S3) but **cannot** distinguish this board from any other
ESP32-S3. Flashing it to the wrong S3 board boots to a blank/garbled screen —
not bricked, just reflash the right firmware. Confirm `FNK0104S` on the board.

## What's here

| File | Flash offset | Source |
|------|--------------|--------|
| `esp32s3-bootloader.bin` | `0x0` | build `bootloader.bin` |
| `twatch-s3-partitions.bin` | `0x8000` | build `partitions.bin` (`partitions_twatch.csv`) |
| `esp32-otadata.bin` | `0xe000` | Arduino-ESP32 `boot_app0.bin` |
| `freenove-s3-40-firmware.bin` | `0x10000` | build `firmware.bin` |

A merged single-file image (write at `0x0`) can be produced with:

```
esptool --chip esp32s3 merge-bin -o merged.bin --flash-mode qio --flash-freq 80m --flash-size 16MB \
  0x0 esp32s3-bootloader.bin 0x8000 twatch-s3-partitions.bin 0xe000 esp32-otadata.bin 0x10000 freenove-s3-40-firmware.bin
```

## Build provenance

Built from [castdragon-hub/SquachWatch-CYD @ `e58120a`](https://github.com/castdragon-hub/SquachWatch-CYD/tree/e58120a)
(`pio run -e freenove-s3-40`): upstream **v1.50.0** plus local screen/touch tuning
(`frame_push`, `cap_touch`, `ui_clear`, `status_light`) for the FNK0104S panel.
Upstream project: [skizzophrenic/SquachWatch-CYD](https://github.com/skizzophrenic/SquachWatch-CYD).

## License

SquachWatch-CYD is **GPL-3.0**; see [`LICENSE`](./LICENSE). The firmware binaries
here are redistributed under that license — corresponding source is at the repos
linked above. This flasher is an unofficial redistribution and is not affiliated
with the SquachWatch authors.
