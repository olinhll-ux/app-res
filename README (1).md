# Hello World Android

A minimal Android app. GitHub Actions builds the APK on every push.

## Get the APK

1. Push this repo to GitHub (branch `main`).
2. Open the **Actions** tab and click the latest **Build APK** run
   (or run it manually with **Run workflow**).
3. Download `hello-world-debug-apk` from the **Artifacts** section at the bottom.
4. Unzip it and copy `app-debug.apk` to your phone.
5. Open it on the phone and allow "Install unknown apps" for your file manager or browser when asked.

The APK is a debug build, signed with the default debug key. That is fine for testing.
