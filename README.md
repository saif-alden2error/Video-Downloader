# Video-Downloader
Cross Platform Video Downloader Built And Organized By Flutter

A simple desktop and mobile video downloader built with **Flutter** and powered by **yt-dlp + FFmpeg**.

Paste a video or playlist URL, preview the available media, choose a format/quality, and download it to a folder you select.

> **Disclaimer:** This project is for downloading content you own or have permission to download. Respect copyright laws and each platform’s Terms of Service.

## Features

- **Cross-platform UI**: Windows, Linux, and Android (Flutter)
- **Paste & fetch workflow**: preview title/thumbnail/channel before downloading
- **Wide site support**: works with sites supported by `yt-dlp'

## Supported Platforms

| Platform | Status | Engine |
|---|---|---|
| Windows | Supported | `yt-dlp` + `ffmpeg` (local binaries) |
| Linux | Supported | `yt-dlp` + `ffmpeg` (local binaries/PATH) |
| Android | Supported (APK/sideload) | `youtubedl-android` (bundled Python + yt-dlp + FFmpeg) |
| iOS | Not included | - |

## How It Works

- **Desktop (Windows/Linux):** The Flutter app calls `yt-dlp` as a process and uses `ffmpeg` for merging/conversion.
- **Android:** The Flutter app communicates with a native Kotlin plugin backed by `youtubedl-android`, which bundles the download engine.

## Project Structure

```text
lib/
  main.dart                      # App entry + theme
  models/media_info.dart         # Metadata parsing, formats, playlist ranges, task model
  screens/home_screen.dart       # Single-screen UI
  services/engine_service.dart   # Desktop process engine + Android method-channel engine
  services/directory_service.dart# Save-folder picker/defaults
  services/settings_service.dart # Saved preferences
android/                         # Android plugin / config
scripts/setup_engine.py          # Downloads yt-dlp/ffmpeg for desktop (Windows/Linux)
bin/                             # Desktop engine binaries (when present)
```

Getting Started (Development)
Prerequisites
- Flutter SDK (https://docs.flutter.dev/get-started/install) (Dart 3.3+ compatible)
- For Windows desktop builds: Visual Studio with Desktop development with C++
- For Android builds: JDK 17 + Android SDK (Android Studio not required)
1. Clone and install dependencies
git clone <your-repo-url>
cd <your-repo-folder>
flutter pub get
2. Generate platform scaffolding (if needed)
flutter create --platforms=windows,linux,android --org=com.example .
This keeps the existing lib/ code and project files.
Run on Desktop (Windows / Linux)
Install desktop engine binaries (yt-dlp + FFmpeg)
Windows/Linux helper script:
python scripts/setup_engine.py
The app looks for binaries in:
- the app folder / bin/ next to the executable
- the project bin/ folder (dev runs)
- system PATH
Run
flutter run -d windows
# or
flutter run -d linux
Build
flutter build windows
flutter build linux
When distributing the Windows build, include the full Release output and place yt-dlp.exe + ffmpeg.exe in a bin\ folder next to video_downloader.exe (or on PATH).
Build for Android
Android is configured with a native plugin (youtubedl-android) for downloading.
flutter build apk --release
Output:
build/app/outputs/flutter-apk/app-release.apk
Android notes
- Install by sideloading the APK.
- On Android 11+, the app may require storage access/all-files access depending on the selected save location/device behavior.
- The app uses a bundled download engine on Android (no separate yt-dlp/ffmpeg install needed).
- Keep the app open during large downloads (no foreground download service).
Usage
1. Paste a video or playlist URL.
2. Click Fetch info.
3. Choose quality/format.
4. For playlists, select specific items/range or use Select all.
5. Choose a save folder.
6. Click Download.
Updating yt-dlp
yt-dlp extractors break occasionally when sites change.
- Desktop: update the yt-dlp binary (or rerun python scripts/setup_engine.py)
- Android: update the youtubedl-android dependency version and rebuild the APK
Known Limitations
- Some sites require login/cookies/DRM and may not work.
- Site support depends on yt-dlp and may change over time.
- Android download reliability can depend on storage permissions and device OEM restrictions.
- Background downloading is not implemented as an Android foreground service yet.
Legal
This tool is intended for personal/legal use only (e.g., your own content or content you are authorized to download). The author/contributors are not responsible for misuse.
