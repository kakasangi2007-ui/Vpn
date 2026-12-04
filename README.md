# Screen Translator

A privacy-focused Android live screen translator built with MediaProjection, ML Kit OCR, and on-device ML Kit translation.

## Features
- Live MediaProjection capture with foreground notification and stop action
- Latin, Chinese, Devanagari, Japanese, and Korean OCR scripts
- 59 ML Kit translation languages
- Configurable 500 ms, 1.5 s, or 3 s capture refresh
- Optional floating overlay (requires system-alert-window permission)
- Offline model download control
- Language swap and copy/share actions
- Local history of the latest 50 translations
- Private-history, dark-theme, and overlay controls
- Android 12+ media projection lifecycle handling
- RTL and accessibility-friendly Compose UI

## Privacy
Screen frames are processed on-device. The app has no network API, analytics, or server dependency. ML Kit model downloads are made only when needed. Translation history is disabled or cleared from Settings and is never backed up or transferred.

## Requirements
- Android 8.0/API 26 or newer
- Internet for the first ML Kit model download
- MediaProjection consent is requested each time capture starts
- Floating overlay is optional and Android 6.0+/API 23+

## Build
```bash
./gradlew assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`

A release build is also configured:
```bash
./gradlew assembleRelease
```

For a signed release, set these GitHub Actions secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD`. Without signing secrets, the release build remains unsigned; the debug APK is installable and is always uploaded.

## GitHub Actions
The workflow is available on `workflow_dispatch` and on pushes to `main`/`master`. Open **Actions → Build Android APK → Run workflow**. It uploads:
- `screen-translator-apk`: installable debug APK
- `screen-translator-release-apk`: debug-signed only when signing secrets are configured

## Limitations
- ML Kit translation models must be downloaded before offline use
- OCR behavior depends on screen resolution, contrast, font, and selected source script
- Android may end MediaProjection capture when the consent session is revoked or the device rotates/shuts down
- Overlay permission must be granted manually in Android Settings
