# Pump Operation Log

Standalone Android app for the Pump Operation Daily Log of Sunamganj Government Medical College.

- Single-activity WebView app; the log table lives in `app/src/main/assets/index.html`.
- All 84 existing entries (17 Sep 2026 – 9 Dec 2026) are embedded as seed data; new entries are stored on the phone in the app's local storage.
- On open, the list shows only the current month (the month selector can switch to any month or all months), and adding an entry jumps straight to it.
- Each day's row is created automatically after midnight (missing days are backfilled, Fridays marked শুক্রবার); he just taps ঠিক করুন and fills in the times. Manual add remains for backdated/extra entries.
- Columns: Date, On Time, Off Time, Total Time, Name of Location, Remarks.
- Build: GitHub Actions (`.github/workflows/build-apk.yml`) builds the debug APK and publishes it as the `apk-v1` release asset.

Build retry: run 2 (checking whether the Android SDK setup failure was transient).
