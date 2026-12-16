# DINO CRISIS 2 — JUNGLE PROTOCOL

Android packaging pipeline for the React + TypeScript + Three.js game source.

## Build an Android APK

1. Upload the original project archive to the repository root with this exact name:
   `dino-crisis-2-jungle-protocol.zip`
2. Open **Actions → Build Android APK → Run workflow** (or push the ZIP to trigger the workflow).
3. Wait for the **Build Android APK** workflow to finish.
4. Download the artifact named `dino-crisis-2-jungle-protocol-debug-apk`.
5. Extract the artifact ZIP and install `app-debug.apk` on an Android device.

The workflow uses Capacitor to package the existing Vite build in an Android application. It does not rewrite the Three.js game engine.

## Build requirements

- Node.js 22
- Java 21
- Android SDK (provided by the GitHub Actions runner)

## Notes

- The first CI build is a debug APK intended for device testing.
- The game renders through Android System WebView using WebGL; device WebView and GPU support affect performance.
- No Gemini API key is required by the current gameplay code.
