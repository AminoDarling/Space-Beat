# 🚀 Space Beat

A neon rhythm game that runs in your browser and on Android. Hit the notes on the beat, build combos, and keep your life bar alive.

**▶ Play in the browser:** https://aminodarling.github.io/Space-Beat/
**📱 Download for Android:** [Latest release](../../releases/latest) (`app-debug.apk`)

---

## Features

- **Two control modes**
  - **Lazy:** one key (Space) or a tap anywhere on the screen
  - **Numpad:** keys 1–9 for a full-keyboard challenge
- **Choose your song**
  - Built-in beat
  - **Load your own MP3**
  - Record your own beat map
- **Three difficulties:** Easy, Normal, Hard
- **Live HUD:** score, combo, accuracy and a life bar
- **Audio sync calibration** to fix latency on any device or headphones
- Plays fullscreen in landscape on Android

## Install on Android

1. Open the [latest release](../../releases/latest) on your phone and download `app-debug.apk`.
2. Open the file. If Android blocks it, allow installs from unknown sources for your browser or file manager when prompted.
3. Tap **Install**, then launch **Space Beat**.

> The APK is debug-signed, which is fine for personal use and sharing with friends.

## How to play

1. Tap **Play**, then pick a mode, a song and a difficulty.
2. Hit the notes as they reach the line. Tap the screen or the **SPACE** bar in Lazy mode, or use keys **1–9** in Numpad mode.
3. Chain hits to grow your combo. Misses drain your life bar.
4. If hits feel early or late, use **Sync −/+** or **Calibrate** on the main menu.

## Project structure

```
Space-Beat/
├── www/
│   └── index.html            # the whole game (HTML, CSS and JS in one file)
├── capacitor.config.json     # Android app settings (name, package ID)
├── package.json              # Capacitor dependencies
└── .github/workflows/
    └── main.yml              # builds the APK automatically on GitHub
```

## Build the APK yourself

**On GitHub (no setup needed):** push a commit, open the **Actions** tab, wait for the green check, then download the `space-beat-apk` artifact from the bottom of the run page.

**Locally** (needs Node 18+, JDK 17 and the Android SDK):

```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

The APK is created at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Tech

Plain HTML5 Canvas and Web Audio, wrapped for Android with [Capacitor](https://capacitorjs.com).
# Space Beat → APK

## Option A: GitHub (no Android Studio needed)
1. Create a new GitHub repo and upload everything in this folder (keep the .github folder).
2. Open the repo's Actions tab → "Build APK" → wait ~3-5 minutes.
3. Open the finished run, download the `space-beat-apk` artifact, unzip, and install app-debug.apk on your phone
   (allow "install unknown apps" when asked).

## Option B: Locally (needs Node 18+, JDK 17, Android SDK)
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk
(Add android:screenOrientation="sensorLandscape" to the <activity> in AndroidManifest.xml for landscape.)
