# FLAM Project

A compact Android + web example that demonstrates camera/frame processing with native (C/C++) code and an optional static web viewer. The Android app uses OpenCV and an NDK/CMake native pipeline; a small TypeScript-based viewer displays sample frames for quick inspection.

## Requirements
- Windows
- Android Studio with Android SDK, NDK and CMake installed
- OpenCV Android SDK (project expects a configured OpenCV_DIR)
- (Optional) Node.js + npm for the web viewer

## Quick start — Android app
1. Install OpenCV for Android:
   - Run the included installer script (PowerShell, Windows):
     powershell -ExecutionPolicy Bypass -File .\install-opencv.ps1
   - Or place the OpenCV Android SDK locally and set OpenCV_DIR accordingly.

2. Verify NDK/CMake availability:
   powershell -ExecutionPolicy Bypass -File .\check-ndk.ps1

3. Open the project directory in Android Studio (File → Open). Let Gradle sync.

4. Build and run:
   - From Android Studio: Build → Make Project, then Run on a device/emulator.
   - From the command line (project root):
     .\gradlew.bat assembleDebug

Notes:
- Native build files: jni/CMakeLists.txt and app/CMakeLists.txt.
- JNI entrypoints and Android code live under app/src/main/java.

## Quick start — Web viewer (static)
1. Build the viewer:
   cd web
   npx tsc -p .

2. Open web/index.html in a browser. The page loads the compiled viewer and example frame(s).

## Important files
- install-opencv.ps1 — helper to download/configure OpenCV SDK
- check-ndk.ps1 — ensures NDK/CMake are available
- app/ — Android app source and Gradle configs
- jni/, app/CMakeLists.txt — native build scripts
- web/ — TypeScript viewer and static assets

## Troubleshooting
- If the native build fails, ensure OpenCV_DIR points to the OpenCV SDK's native/jni location and that NDK/CMake versions match Android Studio settings.
- Use the Gradle sync output and the Android Studio build window for detailed errors.

If you want, I can update OpenCV path defaults or add a short troubleshooting section tailored to the exact error you're seeing.
