# FibreGuard Android App (APK Project)

This folder contains a complete Android WebView project wrapping the **FibreGuard** app (`app/src/main/assets/index.html`) with local storage enabled so saved tips, habit logs, and challenges persist on your phone.

## Option 1: Build the APK in the Cloud (No Android Studio Needed)
1. Create a new GitHub repository and upload all files from this folder (including `.github/workflows/build-apk.yml`).
2. Open the **Actions** tab on GitHub and wait ~2 minutes for **Build FibreGuard APK** to finish (or click **Run workflow**).
3. Download the **FibreGuard-debug-apk** artifact, unzip it, and install `app-debug.apk` on your Android device (allow "Install unknown apps" if prompted).

## Option 2: Build Locally in Android Studio
1. Open this folder in **Android Studio** (Gradle sync will download dependencies automatically).
2. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Locate your APK at `app/build/outputs/apk/debug/app-debug.apk`.

> **Note:** On first launch, an internet connection loads Tailwind, Chart.js, and Lucide icons from CDN; saved progress and tips persist locally on the device via `localStorage`.
