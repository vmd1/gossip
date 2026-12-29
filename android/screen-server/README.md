# On-device screen capture (scrcpy server via Shizuku)

**Status (2026-10-01): Android side implemented and verified on Android 16 and Android 12
emulators, plus one smoke run on a real Samsung SM-S711B (Android 16). Mac viewer built
(`mac/Gossip/Features/ScreenMirror/`); the old `adb`/`scrcpy` pipeline has been removed entirely.**

Gossip bundles the upstream **scrcpy server** (Genymobile/scrcpy v4.1, Apache 2.0,
`app/src/main/assets/scrcpy-server-v4.1.jar`, SHA-256
`deacb991ed2509715160ffdc7907e47b4160eb30d1566217e9047fd5b8850cae`, matches the release's
`SHA256SUMS.txt`), launches it at shell UID through **Shizuku's `newProcess`**, and bridges its
video + control streams to one viewer over an authenticated **WebSocket**. The viewer needs no
`adb`/`scrcpy`. Protocol: `screen.start`/`stop`/`ready`/`error` in `schema/message-types.md`.

The earlier Mac pipeline (bundled `adb` + `scrcpy` binaries, QR wireless-debugging pairing) was
removed: on-device capture is now the only mirroring path, and there is no fallback.

## What was verified, in the order the spike was run

Environment: AVDs `a16` (`system-images;android-36;google_apis;arm64-v8a`) and `a12`
(`android-32;google_apis;arm64-v8a`), Pixel 6 profile, emulator 37.2.12, run headless
(`-no-window -gpu swiftshader_indirect`). **arm64, not x86_64** — the dev machine is an Apple
Silicon Mac, where x86_64 images don't run accelerated. Gossip built with
`./gradlew :app:assembleDebug` (unchanged toolchain) and installed as the real app.
