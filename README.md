# LAN Soccer (Android starter project)

This is the starter project ZIP for the Android soccer game.

## What is included
- Lightweight canvas soccer prototype that runs in a mobile browser/WebView.
- Touch controls: move, sprint, pass and shoot.
- Simple top-down / angled-looking pitch and ball physics.
- Optional camera zoom toggle.
- GitHub Actions workflow to build a debug APK from this repository.

## Important limitations
This is a playable single-device prototype, **not yet the finished 3D game**.
Online/LAN multiplayer is not implemented in this starter. A LAN multiplayer
mode needs a networking host/server and synchronization code, which is a
separate development step.

## Build an APK using GitHub (Android phone instructions)
1. Create/open a GitHub repository.
2. Upload the contents of this ZIP (not the ZIP file itself) to the repository.
3. Open the repository's **Actions** tab.
4. Run the workflow named **Build Android APK** (or push a commit to `main`).
5. When it finishes, open the workflow run and download the `lan-soccer-debug-apk`
   artifact. The APK is inside that downloaded artifact ZIP.
6. On Android, open the APK and allow installation from your browser/files app
   if Android asks.

The workflow builds a debug APK for testing. It is not a Play Store release build.
