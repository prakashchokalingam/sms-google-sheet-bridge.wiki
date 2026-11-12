# Troubleshooting

## "App blocked to protect your device"

See [Installing on Android](Installing-on-Android).

Short version: pause **Scan apps with Play Protect**, install from Files, re-enable it; or use ADB; or use Shizuku with Obtainium/InstallerX.

Do not build a debuggable APK. It does not bypass the check.

## SMS permission is greyed out or restricted

Sideloaded apps may be subject to Android's restricted settings.

Open **Settings -> Apps -> SMS Google Sheet Bridge -> three-dot menu -> Allow restricted settings**, then grant SMS access.

## "App not installed"

- Confirm the SHA-256 matches the release.
- Uninstall an older build only if its application ID or signing key differs.
- v0.1.1 cannot update v0.1.0 in place. Uninstall v0.1.0 first.
- Check free storage.

## Uploads are delayed

- Allow the battery-optimization exemption during onboarding or in Settings.
- Check that the phone has network access.
- Tap **Send now** to test immediately.
- Uploads normally wait until the current window closes. The default window is 60 minutes.

## `Connection OK` fails

- The URL must match `https://script.google.com/macros/s/.../exec`.
- The secret must be at least 32 characters.
- Confirm the Apps Script deployment is a **Web app** with access set to **Anyone**.
- Re-run `setup` and check the execution log for the secret.

## New messages are missing from the sheet

- Confirm the app is configured and SMS permission is granted.
- Confirm the current batch window has closed.
- Check **Settings** for the last error.
- Do not reuse a sheet that already contains v0.1.0 batch rows. The `seq` collision makes the server treat new batches as duplicates.
- Use a new Apps Script project or clear `SPREADSHEET_ID` before `setup`.

## Old messages are not in the new sheet

Backfill is manual. Open **Settings -> Backfill**, choose the number of days, and run it.

The old app's local database does not migrate because v0.1.1 uses a new application ID. If the messages still exist in the phone inbox, backfill can recover them. The old Google Sheet remains as an archive.

## Play Store says the app is restricted

The app cannot be listed on Google Play because it requests SMS permissions without being a default SMS handler. Use GitHub Releases, ADB, or Shizuku/Obtainium.

## Play Protect removes the app after installation

Verify the APK hash and source first. If it is the official release, you can temporarily pause scanning, reinstall, and re-enable scanning. Do not keep Play Protect disabled permanently.
