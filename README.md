# RDS Library — Android WebView APK Project

- **Target URL**: https://rdslibrary.vercel.app/
- **Package Name**: `com.rdslibrary.app`
- **Splash Duration**: 3000ms animated GIF splash before redirecting to `MainActivity`

## Option 1: Build APK with Android Studio (Local)
1. Unzip this folder and open it in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Find the compiled APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Option 2: Build APK Free in Cloud (GitHub Actions, No Android Studio Required)
1. Create a new repository on GitHub and upload all files from this folder.
2. Open the **Actions** tab in your GitHub repository.
3. Run **Build RDS Library Android APK** (or push to `main`).
4. Download the compiled `app-debug.apk` directly from the workflow Artifacts.
