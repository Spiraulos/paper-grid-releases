# Paper Grid

Sideload APKs for the Paper Grid paper-trading dashboard. These builds are for the paper account only. Installing from unknown sources is required.

## Phone (Android, including Galaxy Z Fold)

1. Download `PaperGrid-v1.0.2.apk` from the [v1.0.2 release](https://github.com/Spiraulos/paper-grid-releases/releases/tag/v1.0.2).
2. Open the file and allow installs from this source if prompted.
3. For instant trade alerts, allow background activity and ignore battery optimization for Paper Grid.

The app works folded or unfolded, in portrait and landscape. v1.0.2 fixes touch scrolling (the page could not scroll before, which cut off the book cards and log on the cover screen and in unfolded landscape) and keeps content clear of the navigation bar and taskbar. It installs over v1.0.0 (same signing key), so your settings are kept.

## Watch app (Wear OS 5, Galaxy Watch Ultra)

1. Enable Developer options on the watch, then Wireless debugging.
2. From a computer: `adb pair <watch-ip>:<pair-port>`, then `adb connect <watch-ip>:<connect-port>`, then `adb install PaperGrid-Watch-v1.0.2.apk`.
3. Or use a phone app such as Bugjaeger or Wear Installer 2 to sideload the APK.

The watch app is standalone over Wi-Fi or LTE. Keep the phone app installed if you want instant alerts forwarded to the watch.

## Watch face

1. Sideload `PaperGrid-WatchFace-v1.0.2.apk` the same way as the watch app.
2. On the watch, open the watch face picker and choose **Paper Grid Face**.
3. If prompted, grant complication permission so the face can show book status, P&L and event bursts.

Tapping an event card on the face opens the full animation in the watch app.

## Files

| File | What it is |
|---|---|
| PaperGrid-v1.0.2.apk | Phone app |
| PaperGrid-Watch-v1.0.2.apk | Watch app |
| PaperGrid-WatchFace-v1.0.2.apk | Watch face |

Later updates must be signed with the same key. Source, signing keys and configs are not in this repository.
