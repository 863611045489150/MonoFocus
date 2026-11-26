# MonoFocus — Personal Monochromatic Focus Mode (Reef Fork)

Built on top of the open-source [Reef](https://github.com/aload0/Reef) project (MIT License, Pranav Purwar), customized for personal use (`applicationId = "com.aarush.monofocus"`).

## What's Added
- **Monochromatic Apple HIG Theme** (`ui/Theme.kt`, `res/values/colors.xml`): Pure `#FFFFFF` / `#000000` canvases, `#F5F5F7` / `#1C1C1E` surfaces, `1dp` hairline borders, high-contrast monochrome ink.
- **Smooth Scroll-Wheel Pomodoro & Rest Timer** (`timer/ScrollWheelPicker.kt`, `timer/TimerScreen.kt`): Physics-snapping rotary wheels with optical scale/opacity fade and haptic ticks for Focus and Rest durations.
- **Custom Local MP3 Audio Loader** (`audio/FocusAudioManager.kt`, `audio/FocusAudioCard.kt`, wired into `accessibility/FocusModeService.kt`): Pick any local `.mp3`, loop during Focus, auto-pause on Rest, adjust volume.
- **Pinned Study PDFs Vault & Allowed Apps Dock** (`vault/FocusVaultManager.kt`, `vault/InAppPdfViewerDialog.kt`, `vault/FocusVaultSection.kt`): Pin PDFs/files with native in-app `PdfRenderer` viewing plus quick-launch dock for allowed apps (WhatsApp, Gemini, ChatGPT, Claude, etc.) synced with Reef's `Whitelist`.
- **Monochrome Home Screen Widget** (`widget/FocusWidgetProvider.kt`, `res/layout/widget_focus_mode.xml`): Live countdown, Focus/Rest status, and one-tap jump into Focus Mode.

## Build Your APK (Zero Coding)
1. Create a private repository on GitHub and upload all files from this folder (including `.github/workflows/android.yml`).
2. Open the **Actions** tab on GitHub and let **Android CI** finish (~3 minutes).
3. Download the **`app-debug`** artifact, unzip it, and install the `.apk` on your Android phone.
