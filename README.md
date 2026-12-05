# For Sara ♡ — Android project

This is an Android WebView app that packages the romantic letter experience locally. The song ("Say Yes to Heaven") is bundled in the APK as `app/src/main/res/raw/say_yes_to_heaven.mp3` and played with native Android `MediaPlayer`, so it works offline.

## Build an APK with Android Studio
1. Install Android Studio (with Android SDK 35).
2. Open this folder (`ForSara_Android_Project`) as a project.
3. Let Gradle sync finish.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Build in GitHub Actions
Create a GitHub repository and upload the **contents** of this folder to the repository root (so `app/`, `build.gradle`, and `.github/` are at the top level). The workflow at `.github/workflows/build-apk.yml` builds the debug APK and makes it available as an Actions artifact. After the run succeeds, open the workflow run under **Actions**, then download the `For-Sara-APK` artifact.

The project uses a simple native Android activity with a local HTML/CSS/JS experience. No Flutter SDK is required.
