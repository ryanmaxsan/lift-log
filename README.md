# Lift Log (Android)

Offline workout logger for a 12-week program. A thin Android WebView app that loads
`app/src/main/assets/index.html` and `xlsx.full.min.js` from inside the APK, so it needs no network.

- Data is kept in the app's local storage on the phone.
- Export to Excel and backups go through the Android share sheet (choose Google Drive) or to Downloads.
- Pushing to `main` builds the APK on GitHub and attaches `LiftLog.apk` to a new Release.

The signing key is committed on purpose: every build must be signed with the same key so a new APK
installs over the old one without wiping your data. Keep this repository private.
