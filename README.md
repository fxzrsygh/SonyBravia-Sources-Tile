# TV Sources Tile (`com.custom.tvsources`)

A tiny, zero-permission Android TV launcher shortcut app designed for custom launchers (such as `lightweight_androidtv_launcher`) and Sony Bravia TVs. 

Launching the app immediately sends `KEYCODE_TV_INPUT` (`KeyEvent 178`)—simulating a press of the **Input / Sources** button on the TV remote—and closes itself without leaving any background service running in memory.

## Features
- **Lightweight:** ~20 KB APK with no UI (`Theme.NoDisplay`) and zero background RAM usage.
- **No Permissions Required:** Doesn't request network, storage, or accessibility permissions.
- **Cloud-Compiled:** Built automatically via GitHub Actions without needing Android Studio or a local SDK.

## How to Build / Download
1. Go to the **Actions** tab in this repository.
2. Select the latest successful **Build Sources APK** workflow run.
3. Scroll down to **Artifacts** and download **`TV-Sources-APK`**.
4. Extract the `.zip` file to get `app-debug.apk`.

## Installation
1. Transfer `app-debug.apk` to your Android TV (via ADB, USB drive, or an app like *Send Files to TV*).
2. Install the APK (`adb install app-debug.apk` or using a file manager on the TV).
3. Open your launcher's app drawer / `+` menu and pin **Sources** to your home screen.
