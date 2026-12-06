# Pump Operation Log

Standalone Android app for the Pump Operation Daily Log of Sunamganj Government Medical College.

- Single-activity WebView app; the log table lives in `app/src/main/assets/index.html`.
- All 81 existing entries (17 Sep 2026 – 6 Dec 2026) are embedded as seed data; new entries are stored on the phone in the app's local storage.
- Columns: Date, On Time, Off Time, Total Time, Name of Location, Remarks.
- Build: GitHub Actions (`.github/workflows/build-apk.yml`) builds the debug APK and publishes it as the `apk-v1` release asset.
