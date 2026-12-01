# Chai Tycoon — updates

This repo only hosts finished, tested game builds for Chai Tycoon's auto-update system. No source code lives here.

Each release `apk-<build>` contains:

- `latest.json` — what the game checks on launch (build number, bundle URL, sha256 checksum, minimum native level, APK link, notes)
- `ota-<build>.zip` — the web game bundle the app downloads in the background and applies on the next launch
- `ChaiTycoon-1.0.<build>.apk` — the full Android app, only needed when the native layer changes

The app reads `https://github.com/pranamyaupadhyayyt01-oss/chai-tycoon-updates/releases/latest/download/latest.json`.
