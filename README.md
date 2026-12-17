<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/20f473de-2b61-439a-b4cb-de4b203c0482

## Run Locally

**Prerequisites:**  [Android Studio](https://developer.android.com/studio)


1. Open Android Studio
2. Select **Open** and choose the directory containing this project
3. Allow Android Studio to fix any incompatibilities as it imports the project.
4. Select a device or emulator and run the app. Local debug builds use Android's default debug key when the project has no `debug.keystore`.

To build from PowerShell with Android SDK 36.1 and JDK 17 configured, run `.\gradlew.bat assembleDebug`. The APK is in `app/build/outputs/apk/debug/`.

Use JDK 21 to run the Android 36 Robolectric suite with `.\gradlew.bat testDebugUnitTest`.
