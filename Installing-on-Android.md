# Installing on Android

Google Play Protect's enhanced fraud protection blocks apps installed from a browser, messaging app, or file manager when the APK declares sensitive permissions such as `RECEIVE_SMS` or `READ_SMS`.

The dialog says **App blocked to protect your device** and usually has only an **OK** button. Allowing **Install unknown apps** does not bypass it. This is an install-source check, not a Play Store policy decision.

The release APK is signed and contains no deployment URL or shared secret.

## Verify the download

```bash
shasum -a 256 sms-google-sheet-bridge.apk
```

Expected for v0.1.1:

```text
f32f3e0f2f55b72c6d7b1701340784d8c1f1efd2e30f1eb3f6e8f9ff73502c65
```

## Option 1: Pause Play Protect for one install (least work)

This turns off scanning for every app you install while it is off.

1. Open **Play Store -> profile -> Play Protect -> gear**.
2. Turn off **Scan apps with Play Protect**.
3. Install the APK from **Files**.
4. Turn **Scan apps with Play Protect** back on immediately.

If the toggle is greyed out, **Advanced Protection** is enabled. Open **Settings -> Security & privacy -> Advanced Protection**, turn it off, restart if prompted, install, then turn it back on.

Future updates may need the same workaround. The block only runs at install time, but Play Protect can still scan installed apps later.

## Option 2: ADB (recommended when a computer is available)

ADB installs do not use the browser/file-manager check and Play Protect stays enabled.

1. Enable **Developer options -> USB debugging** on the phone.
2. Connect it to the computer and authorize the connection.
3. Install:

```bash
adb devices
adb install -r sms-google-sheet-bridge.apk
```

4. Android may mark SMS access as restricted for sideloaded apps. Open **Settings -> Apps -> SMS Google Sheet Bridge -> three-dot menu -> Allow restricted settings**, then grant SMS access.

For updates, repeat `adb install -r` with the new APK.

## Option 3: Shizuku + Obtainium or InstallerX (no PC, keeps Play Protect on)

Shizuku runs an on-device ADB service through Wireless debugging. An installer authorized by Shizuku bypasses the browser/file-manager check.

1. Install **Shizuku** from Google Play.
2. Enable **Developer options** and **Wireless debugging**.
3. In Shizuku, use **Pairing** and then **Start**.
4. Install **Obtainium** or **InstallerX Revived**, and authorize it in Shizuku.
5. Install the APK through Obtainium/InstallerX.

Obtainium can also track this repository's GitHub releases and install future updates through Shizuku. This is the best no-computer option if you want set-and-forget updates.

## What does not work

- **Debuggable APK:** it does not bypass the check and exposes app data and debugging interfaces.
- **F-Droid or Obtainium alone:** they use the normal package installer and can still be blocked. The Shizuku authorization is what bypasses the check.
- **Install anyway:** this specific fraud-protection dialog usually does not offer it.
- **Play Store listing:** Play restricts SMS permissions to default SMS handlers and narrow exemptions.
- **Notification-listener rewrite:** notification-listener permission is also on the blocked-permission list.

## After installation

- Open the app and complete onboarding.
- Grant **RECEIVE_SMS** for live capture and **READ_SMS** only if you want backfill.
- Allow the battery-optimization exemption if uploads are delayed.
- Continue with [Setup](Setup).

## Play Protect appeal

If you distribute this app publicly and Google blocks it even after users follow these steps, you can file a Play Protect appeal with the package name and signing certificate SHA-256:

```text
Package: io.github.prakashchokalingam.smsgooglesheetbridge
Certificate SHA-256: 70f52c78919d2a627b949d8f856bb925e0e9da49fc6bf402020dadd21a81a070
```

Appeals are reviewed by Google and are not guaranteed. Do not submit false permission declarations.
