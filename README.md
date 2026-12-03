# Paper Grid

Sideload APKs for the Paper Grid paper-trading dashboard. These builds are for the paper account only. Installing from unknown sources is required.

## Phone (Android, including Galaxy Z Fold)

1. Download `PaperGrid-v1.0.5.apk` from the [v1.0.5 release](https://github.com/Spiraulos/paper-grid-releases/releases/tag/v1.0.5).
2. Open the file and allow installs from this source if prompted.
3. For instant trade alerts, allow background activity and ignore battery optimization for Paper Grid.

The app works folded or unfolded, in portrait and landscape. v1.0.5 plays each new trade animation once (no looping) and loads its screens from the `ui/` folder of this repository, so dashboard changes reach the app without a new APK. It installs over v1.0.0–v1.0.4 (same signing key), so your settings are kept.

## Watch app + watch face (Galaxy Watch Ultra, Wear OS 5 or newer)

Install these from a computer (or a phone ADB app) over Wi-Fi ADB. Do not open the APK in the watch's own browser and do not send it through a chat or messaging app: if the watch receives anything that is not the exact APK (an HTML page, a truncated or re-encoded file), it shows `Failed to parse ... base.apk: Failed to load asset path`. The APKs themselves are valid (see below).

1. Download `PaperGrid-Watch-v1.0.5.apk` and `PaperGrid-WatchFace-v1.0.5.apk` (and the `.sha256` files) on the computer. Check the sizes: phone app 560,917 bytes, watch app 1,634,803 bytes, watch face 410,715 bytes.
2. On the watch: Settings > About watch > Software, tap *Software version* 7 times to enable Developer options. Then Settings > Developer options > turn on *ADB debugging* and *Debug over Wi-Fi* (the watch and the computer must be on the same Wi-Fi).
3. In Debug over Wi-Fi tap *Pair new device*. It shows a pairing IP:port and a 6-digit code. On the computer: `adb pair <watch-ip>:<pairing-port>` and enter the code.
4. Back on the Debug over Wi-Fi screen read the IP address and port (a different port) and run `adb connect <watch-ip>:<port>`.
5. Install both: `adb install -r PaperGrid-Watch-v1.0.5.apk` then `adb install -r PaperGrid-WatchFace-v1.0.5.apk`. Or run `./install-on-watch.sh <watch-ip>:<port>`, which checks the files first.
6. Select the face: long-press the current watch face, swipe to the end, tap +, choose *Paper Grid Face*. Open the *Paper Grid* app once so it can start feeding the face.

From a phone instead of a computer: use an ADB app such as Wear Installer 2 or Bugjaeger. Pick the downloaded APK file from the phone's storage (not a link).

If it still fails, run `adb install -r` and send the full `Failure [...]` line, or check the file on the watch: `adb push PaperGrid-WatchFace-v1.0.5.apk /data/local/tmp/` then `adb shell sha256sum /data/local/tmp/PaperGrid-WatchFace-v1.0.5.apk` must equal the value in the `.sha256` file.

The watch app is standalone over Wi-Fi or LTE. Keep the phone app installed if you want instant alerts forwarded to the watch.

## Files

| File | What it is |
|---|---|
| PaperGrid-v1.0.5.apk | Phone app |
| PaperGrid-Watch-v1.0.5.apk | Watch app |
| PaperGrid-WatchFace-v1.0.5.apk | Watch face |

## ui/ folder (remote app UI)

`ui/manifest.json` and `ui/b/<hash>/` hold the compiled web UI the phone app loads at runtime. Every file is listed with its SHA-256 and the app verifies each one before using it; a bundle that fails to start is ignored and the app uses the UI built into the APK. The UI contains no data, feed names or credentials. It is updated automatically from the box whenever the dashboard changes.

Later APK updates must be signed with the same key. Source code, signing keys and configs are not in this repository; only the compiled UI bundle is.
