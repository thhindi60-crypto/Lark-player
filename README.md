# Lark Player — Android Project (WebView APK)

This Android Studio / Gradle project wraps your `lark_player.html` as a standalone Android app with:
- Local audio, video, `.lrc` lyrics, and JSON backup file picker support (`onShowFileChooser`)
- Runtime media permission handling (`READ_MEDIA_AUDIO` / `READ_MEDIA_VIDEO` on Android 13+)
- Hardware-accelerated WebView with `localStorage` persistence and autoplay enabled
- Android Back button support that closes open overlays before exiting
- Vector launcher icon matching the Lark Player branding

## Option 1: Build APK on GitHub Actions (No Android Studio needed)
1. Extract this ZIP and upload all files to a new GitHub repository.
2. Open the **Actions** tab and run **Build Lark Player APK** (it also runs automatically on push to `main`).
3. Download **`lark-player-debug-apk`** (`app-debug.apk`) from the workflow run artifacts and install it on your Android phone.

## Option 2: Build locally in Android Studio
1. Extract this ZIP and open the `lark-player-android` folder in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find your APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Notes
- Your HTML currently loads Tailwind CSS from `https://cdn.tailwindcss.com/3.4.17`. The device needs internet access on first load for Tailwind styling to render properly.
- Android WebView does not support `webkitdirectory` folder scanning the same way desktop browsers do; use **Add more music** / **Add local video** to multi-select files from your phone.
