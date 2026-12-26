# m5stopwatch-firmware — custom firmware image for the M5Stack StopWatch

**Website:** [m5stopwatch-apps.web.app](https://m5stopwatch-apps.web.app) · **Site source:** [m5stopwatch-apps-site](https://github.com/stefpappas/m5stopwatch-apps-site) · **GitHub Pages mirror:** [stefpappas.github.io/m5stopwatch-apps-site](https://stefpappas.github.io/m5stopwatch-apps-site/)

This repo holds **one file**: the complete custom firmware app image for the **M5Stack StopWatch (C152)** — the easy path for anyone who just wants the apps on the watch without building anything. Each app's own source lives in its own repo (below); this image is the whole build, with every app in it.

## Ready-to-flash image

`firmware/StopWatch-UserDemo-full-20261227.bin` — 3,835,216 bytes

- sha256: `3fe8f31ff96ef4a820f0c3b364a666424a0f4762a536b92227b6eacb54d2d3cd` (also in `firmware/*.sha256`)
- Flash the **app partition** at `0x20000` — bootloader, partition table and NVS of the watch stay untouched:

```bash
esptool.py --chip esp32s3 -p <PORT> -b 921600 write-flash 0x20000 firmware/StopWatch-UserDemo-full-20261227.bin
```

After flashing open the launcher and pick an app. Build: [M5Stack M5StopWatch-UserDemo](https://github.com/m5stack/M5StopWatch-UserDemo) V1.0 (MCUI / mooncake-ui), ESP-IDF v5.5.5, ESP32-S3, 16 MB flash.

## What is in the image

Built-in / stock: Launcher, Settings (Setup), Alarm Clock, Watch Face, Stopwatch, Badge, IMU.

Custom apps:

| App | Source repo |
|---|---|
| **BLE MIDI** (watch → M-VAVE FM-1 over BLE MIDI) | [m5stopwatch-app-blemidi](https://github.com/stefpappas/m5stopwatch-app-blemidi) |
| **NFC Card** (Unit RFID2 reader, notes page) | [m5stopwatch-app-nfc](https://github.com/stefpappas/m5stopwatch-app-nfc) |
| **Sensors** (live web dashboard, mic stream) | [m5stopwatch-app-sensors](https://github.com/stefpappas/m5stopwatch-app-sensors) |
| **ToF 90** (Unit Mini ToF-90 distance) | [m5stopwatch-app-tof](https://github.com/stefpappas/m5stopwatch-app-tof) |
| **Theremin** (gesture synth) | [m5stopwatch-app-theremin](https://github.com/stefpappas/m5stopwatch-app-theremin) |
| **Metronome** | [m5stopwatch-app-metronome](https://github.com/stefpappas/m5stopwatch-app-metronome) |
| **Tuner** | [m5stopwatch-app-tuner](https://github.com/stefpappas/m5stopwatch-app-tuner) |
| **Wi-Fi Test** | [m5stopwatch-app-wifitest](https://github.com/stefpappas/m5stopwatch-app-wifitest) |

The image carries the 8 apps above. It is built **without** the private `app_chat` / `app_voice` apps (they default to a local LAN address)
and without the remaining custom apps (BPM Tempo, Audio.FFT, FLUX TIME, Gravity Maze, Locksport, Maracas, Medaka, Mini Scale, AudioPlayer, Tamagotchi) —
those live only in the full local source tree.

## Only want one app?

Every app repo above carries the app's own files (source, view, icon, any `common/` / `required-hal/` pieces, a `sdkconfig.defaults.snippet`) to add it to a clean [M5StopWatch-UserDemo](https://github.com/m5stack/M5StopWatch-UserDemo) project — its README has the install steps and the build/flash commands. Or simply flash this image and use the app you want; the launcher lists everything.

## Licence

MIT — see [LICENSE](LICENSE) (Copyright (c) 2026 stefpappas and M5Stack Technology CO LTD). Bundled third-party components and their licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) (the image excludes the AGPL-licensed `app_kkavatar`).

## Support the project

- ♥ **GitHub Sponsors:** https://github.com/sponsors/stefpappas
- ☕ **Ko-fi:** https://ko-fi.com/watchapps
- **Parts used / affiliate links:** https://m5stopwatch-apps.web.app (buying through them supports development at no extra cost)
