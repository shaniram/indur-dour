# ইঁদুর দৌড় — অনন্ত শান্তির মহাদৌড়

A relaxing, single-file Bengali endless runner browser game featuring witty Bengali voice commentary, gentle humor, and life philosophy.

**Play Live:** https://shaniram.github.io/indur-dour/

## Features

- **Endless Peaceful Run** — Keep going until Peace hits 0% or Fatigue reaches 100%.
- **Embedded Bengali Voice Commentary** — 12 built-in audio clips plus procedural Web Audio sound effects (toggleable).
- **3 Pace Modes** — শান্ত (Calm), ছন্দময় (Rhythmic), and চঞ্চল (Lively).
- **Local High Scores** — Best distance, earnings, and survival time saved in `localStorage`.
- **Single-File App** — Zero build step required; all styles, logic, and audio assets are self-contained inside `index.html`.

## Controls

- **Drag up / down:** Move the mouse character across lanes.
- **Tap:** Jump.
- **Collect চা ও ফুল (Tea & Flowers):** Maintain peace and reduce fatigue.

## Run Locally

Open `index.html` directly in any modern web browser.

## Build Android APK

This repository includes a GitHub Actions workflow ([`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml)) that wraps `index.html` with Capacitor 8 and builds an installable Android debug APK (`indur-dour-debug.apk`).

1. Push changes to `main`, or go to **Actions → Build Android APK → Run workflow**.
2. Wait for the build to complete.
3. Download the **`indur-dour-debug-apk`** artifact and install `indur-dour-debug.apk` on your Android device (Android 7.0+).

Note: GitHub Pages continues to serve `index.html` directly from the repository root.
