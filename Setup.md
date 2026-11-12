# Setup

## 1. Use a fresh Apps Script project

For v0.1.1, create a **new Apps Script project**. Do not reuse a sheet that already contains v0.1.0 batch rows.

The app's batch `seq` starts at 1 on a fresh install. The server treats a repeated `seq` as an already-uploaded batch and returns success without writing rows. Reusing an old sheet can therefore silently drop new messages.

If you are reusing an existing Apps Script project, clear the `SPREADSHEET_ID` Script Property before running `setup` so a new sheet is created.

## 2. Deploy the endpoint

1. Open <https://script.google.com> and create a new project.
2. Replace `Code.gs` with [`apps-script/Code.gs`](https://github.com/prakashchokalingam/sms-google-sheet-bridge/blob/main/apps-script/Code.gs).
3. Project Settings -> enable **Show "appsscript.json"** and replace it with [`apps-script/appsscript.json`](https://github.com/prakashchokalingam/sms-google-sheet-bridge/blob/main/apps-script/appsscript.json).
4. Run `setup` once and approve permissions.
5. Read the execution log:
   - `Shared secret:` a generated 64-character secret.
   - `Spreadsheet:` the new sheet URL.
6. Deploy: **Deploy -> New deployment -> Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**
7. Copy the Web App URL. It must end in `/exec`.

## 3. Configure the app

1. Open the app.
2. Complete onboarding or open **Settings**.
3. Enter the Web App URL and shared secret.
4. Tap **Save and test**. `Connection OK` means the signature and endpoint work.
5. Grant SMS permissions and allow background running.

Defaults: 60-minute upload windows, mask mode, code sweep on, contacts off, 7-day backfill.

## 4. Recover old messages

The app does not import history automatically.

1. Open **Settings -> Backfill**.
2. Choose 1-90 days (default 7).
3. Tap **Run backfill**.

Backfill reads the default SMS inbox, applies the current rules, queues missing messages, and uploads them in batches. It does not delete SMS from the phone inbox.

Messages already uploaded by v0.1.0 remain in the old Google Sheet. They are not migrated.

## 5. Verify

- Send a test SMS and check the **Messages** tab.
- Confirm the row appears in the new sheet after the window closes, or tap **Send now**.
- Confirm OTPs are masked or skipped.
- Check that successful uploads clear the app's queued copy while the sheet keeps the rows.

See the [README](https://github.com/prakashchokalingam/sms-google-sheet-bridge#readme) for redaction rules, batching, the sheet schema, and the security model.
