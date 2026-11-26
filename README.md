# Our Story — Android APK

This repository is configured to build the supplied website as an Android APK using GitHub Actions.

## Build

1. Upload the contents of this folder to the root of your GitHub repository (keep the `.github/workflows/build-apk.yml` path).
2. Open the repository's **Actions** tab.
3. Select **Build Android APK** and press **Run workflow** (or push a commit to `main`).
4. When the run finishes successfully, open it and download the **Our-Story-APK** artifact.
5. Extract the downloaded ZIP and install `app-debug.apk` on your Android phone.

The build is a debug APK intended for testing and personal installation.
