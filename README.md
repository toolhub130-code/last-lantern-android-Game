# Last Lantern – Android APK build

This project wraps the existing `Last Lantern.html` game in an Android WebView using Capacitor. The original game source is preserved at `www/index.html`.

## Build from an Android phone (no Termux or laptop)

The APK is built in GitHub's cloud using GitHub Actions.

1. Sign in to GitHub in your phone browser and create a **new empty repository** named `last-lantern-android`. A free public repository is simplest for Actions.
2. Upload the contents of this ZIP to the repository's `main` branch. Make sure the `.github/workflows/build-apk.yml` file is included. GitHub's web upload may hide dot-folders; if so, create `.github/workflows/build-apk.yml` using **Add file → Create new file** and paste the workflow from this project.
3. Open the repository's **Actions** tab. Select **Build Last Lantern APK** and tap **Run workflow** if it has not started automatically.
4. Wait for the workflow to finish successfully. Open the completed run, scroll to **Artifacts**, and download `Last-Lantern-debug-APK`.
5. Extract the downloaded ZIP on your phone, tap `app-debug.apk`, and allow installation from that browser/files app if Android asks.

## Notes

- This creates a **debug APK** for personal testing, not a signed release for Google Play.
- The Android package ID is `com.dp.lastlantern`.
- The original HTML is copied unchanged. This wrapper does not add native features or change gameplay.
- If the build fails, open the failed GitHub Actions run and share its error log.
