# Sakendar — Android Application (`com.sakendar.app`)

Production-ready Android application for [https://sakendar.vercel.app/](https://sakendar.vercel.app/) built with Capacitor 7, React + TypeScript + Vite, and Kotlin.

## Architecture

- **Web Layer (`https://sakendar.vercel.app/`)**: Preserves the full live Next.js portfolio (Home, About, Skills, Projects, Experience, Education, GitHub, Contact) and automatically receives updates on every website deployment.
- **Offline Fallback Shell (`src/`)**: Local React + TypeScript + Tailwind application bundled into `android/app/src/main/assets/public`. When the device is offline, `MainActivity.kt` serves the cached portfolio snapshot (Overview, Projects, Skills, Contact) and automatically reconnects when internet returns.
- **Native Android Layer (`android/app/src/main/java/com/sakendar/app/`)**:
  - `MainActivity.kt`: Android 12+ `SplashScreen`, `SwipeRefreshLayout` pull-to-refresh, top loading `ProgressBar`, `ConnectivityManager.NetworkCallback` auto-reconnect, `OnBackPressedDispatcher` double-tap exit, `DownloadManager` HTTPS/PDF downloads, Chrome Custom Tabs external browser, deep links (`https://sakendar.vercel.app/*` & `sakendar://*`), and Android 13+ notification permission handling.
  - `UrlPolicy.kt`: Strict HTTPS-only domain allowlist (`sakendar.vercel.app` internal, external HTTPS → Custom Tabs, `mailto:`/`tel:`/`sms:` → native intents, insecure schemes blocked).
  - `SakendarNativePlugin.kt`: Scoped Capacitor native bridge for production reload, connection status, and native Android share sheet.

## Prerequisites

- Node.js 20+ (`npm`)
- Java JDK 17
- Android Studio / Android SDK (Compile & Target SDK 35, Min SDK 23 / Android 6.0+)

## Setup & Development

```bash
# 1. Install dependencies
npm install

# 2. Build the offline React/TypeScript shell and sync Android assets
npm run build
npx cap sync android

# 3. Open in Android Studio
npm run cap:open
```

## Build Commands (APK & AAB)

Ensure `ANDROID_HOME` (or `android/local.properties` with `sdk.dir=...`) is configured:

```bash
# Debug APK
npm run android:debug
# Output: android/app/build/outputs/apk/debug/app-debug.apk

# Release AAB (Google Play)
npm run android:bundle
# Output: android/app/build/outputs/bundle/release/app-release.aab

# Release APK
npm run android:release
# Output: android/app/build/outputs/apk/release/app-release.apk
```

For signed release builds, copy `android/keystore.properties.example` to `android/keystore.properties` and configure your `.jks` keystore. Never commit keystores or `keystore.properties`.

## Testing

```bash
npm run typecheck
npm test
```

## Optional Firebase Push Notifications

`android/app/build.gradle` automatically enables the `com.google.gms.google-services` plugin when `android/app/google-services.json` is present. Place your Firebase `google-services.json` in `android/app/` (gitignored) to activate FCM without code changes.

## Google Play Preparation

See [docs/GOOGLE_PLAY_RELEASE.md](https://github.com/sakendarali/SakendarAndroidApp/blob/main/docs/GOOGLE_PLAY_RELEASE.md) for the complete store listing, Data Safety declaration, privacy policy checklist, and release signing workflow.
