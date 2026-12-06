# Jungle Run (offline Android game)

An original, Temple-Run-inspired endless runner prototype. It uses a local HTML5 canvas inside an Android WebView, so gameplay assets and logic are bundled in the app and no internet permission is requested.

## Features
- Three-lane endless runner with pseudo-3D perspective
- Swipe left/right, jump and slide
- Coins, obstacles, increasing speed, distance and local best score
- Pause, restart and game-over screens
- Portrait orientation, immersive full-screen display
- Offline by design (no network permission)

## Build APK
1. Install Android Studio with Android SDK Platform 36 and JDK 17.
2. Open this folder in Android Studio.
3. Allow Gradle sync to complete.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the generated APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).

For command-line build on a machine with Gradle installed:
`gradle assembleDebug`

The project targets Android API 36 and supports Android 6.0+ (minSdk 23). The visuals are lightweight 2D pseudo-3D, not a full 3D engine build. Replace the procedural art and tune gameplay before publishing.


## Build a ready-to-install APK in GitHub (no Android Studio required)

This project includes a GitHub Actions workflow at `.github/workflows/android-apk.yml`.

1. Sign in to GitHub and create a **new private repository** (or public if you prefer).
2. Extract this ZIP on your computer.
3. Upload the extracted project files and folders to the repository's `main` branch. Make sure the `.github/workflows/android-apk.yml` file is included. GitHub's web upload may hide dot-folders; if so, use GitHub Desktop or `git` to upload the full folder.
4. In the repository, open **Actions** and select **Build Jungle Run APK**.
5. If prompted, enable GitHub Actions, then select **Run workflow**.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run and download the **JungleRun-debug-apk** artifact.
8. Extract the downloaded artifact ZIP. It contains `app-debug.apk`. Transfer it to your Android phone and tap it to install.

The workflow compiles a debug APK. It is suitable for testing and personal installation; it is not a signed release package for Play Store publication. GitHub account sign-in and internet access are needed for the cloud build, but the installed game itself runs offline.
