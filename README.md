# Age Calculator Android App

A small Android test app that calculates age in years, months, and days from a selected date of birth.

## Build an APK using GitHub Actions

1. Create a new GitHub repository.
2. Upload the contents of this ZIP file to the repository (keep the `.github` folder).
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab.
5. Select **Build Android APK** and click **Run workflow**, or push a commit to `main`.
6. When the workflow finishes successfully, open the workflow run.
7. Under **Artifacts**, download `age-calculator-debug-apk`.
8. Extract the downloaded artifact ZIP. The APK is `app-debug.apk`.

## Install on an Android phone

Transfer `app-debug.apk` to your phone and open it. You may need to allow installation from that file manager/browser when Android asks.

This is a **debug APK** for testing, not a Play Store release build. It has no signing/release configuration.
