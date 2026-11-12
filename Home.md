# SMS Google Sheet Bridge

An Android app that forwards incoming SMS to a Google Sheet, with OTP and sensitive-code redaction performed on the phone first.

The app is self-hosted. You own the Google Sheet, you deploy the Apps Script endpoint, and there is no vendor backend or analytics.

## Start here

- [Installing on Android](Installing-on-Android) — Play Protect blocks, ADB, Shizuku/Obtainium, and updates.
- [Setup](Setup) — fresh Apps Script project, deployment, app configuration, and backfill.
- [Troubleshooting](Troubleshooting) — install failures, restricted settings, upload errors, and sheet migration.

## Download

- [Latest APK](https://github.com/prakashchokalingam/sms-google-sheet-bridge/releases/latest/download/sms-google-sheet-bridge.apk)
- [All releases](https://github.com/prakashchokalingam/sms-google-sheet-bridge/releases)
- [README](https://github.com/prakashchokalingam/sms-google-sheet-bridge#readme)

Version 0.1.1 · Android 8.0 (API 26) or newer.

SHA-256: `f32f3e0f2f55b72c6d7b1701340784d8c1f1efd2e30f1eb3f6e8f9ff73502c65`

## Important

- Google Play Protect can block installation because the app requests SMS access. The block is install-time, not a Play Store listing decision.
- Do not use a debuggable APK to work around it.
- Use a new Apps Script project or sheet for v0.1.1. Do not reuse a sheet that already contains v0.1.0 batch rows.
- Side-load only. The app is not published on Google Play because Play restricts SMS permissions.
