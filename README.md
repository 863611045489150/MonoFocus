<p align="center">
  <img src="monofocus-icon.svg" width="120" alt="MonoFocus logo">
</p>

<h1 align="center">MonoFocus</h1>

<p align="center">
  A calm, black-and-white focus app for Android.<br>
  One task. One timer. No distractions.
</p>

<p align="center">
  <a href="https://github.com/863611045489150/MonoFocus/actions/workflows/android.yml"><img src="https://img.shields.io/github/actions/workflow/status/863611045489150/MonoFocus/android.yml?style=flat&color=000000&logo=githubactions&logoColor=white&label=CI" alt="Android CI"></a>
  <img src="https://img.shields.io/badge/Platform-Android%208.0%2B-000000?style=flat&logo=android&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Version-4.3.0-000000?style=flat" alt="Version">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-000000?style=flat" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/863611045489150/MonoFocus/actions"><strong>Download Latest APK &rarr;</strong></a>
</p>

---

<p align="center">
  <img src="screenshots/home.webp" width="180" alt="Home Screen">
  &nbsp;&nbsp;
  <img src="screenshots/timer.webp" width="180" alt="Timer">
  &nbsp;&nbsp;
  <img src="screenshots/running.webp" width="180" alt="Focus Session">
  &nbsp;&nbsp;
  <img src="screenshots/whitelist.webp" width="180" alt="Allowed Apps">
</p>

---

## Features

**Focus**
- Pomodoro and rest timer with smooth scroll wheels and haptic ticks
- Block distracting apps and websites while you focus
- Daily app limits and scheduled routines
- Mindful launch: a short pause before opening an app
- Focus stats to track your sessions

**Study tools**
- Pin study PDFs and read them in-app
- Quick-launch dock for your allowed apps
- Play your own MP3 during focus, paused automatically on rest
- Home screen widget with a live countdown

**Design**
- Pure monochrome theme, light and dark
- Clean surfaces, hairline borders, high contrast
- Dynamic Material You monochrome theming on Android 13+

---

## Build the APK

### Option 1: GitHub Actions (no setup)

1. Open the [**Actions**](https://github.com/863611045489150/MonoFocus/actions) tab.
2. Select the latest completed run on **main** (e.g. Android CI).
3. Under **Artifacts**, download **app-debug** or **app-release**.
4. Unzip the file and install the `.apk` on your phone.

### Option 2: Build locally

Requirements: JDK 21 and the Android SDK (platform 37 / compile SDK 35).

```bash
git clone https://github.com/863611045489150/MonoFocus.git
cd MonoFocus
./gradlew assembleDebug
```

The APK appears in `app/build/outputs/apk/debug/`.

---

## Install

1. Copy the APK to your phone.
2. Allow **Install unknown apps** for the app you opened it from.
3. Open the APK and tap **Install**.

---

## Permissions

MonoFocus needs a few permissions to block apps and track usage. Android will ask you to grant them manually:

- **Accessibility service** to detect and block distracting apps
- **Usage access** to measure screen time
- **Notifications** for timers and summaries

Everything stays on your device.

---

## Credits & License

Built on [Reef](https://github.com/aload0/Reef) by Pranav Purwar, released under the [MIT License](LICENSE).
