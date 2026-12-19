# TikTok TV Admin (Android App)

Native Android administration app (`com.tiktoktv.admin`) for **TikTok TV**.

## Download APK
Get the latest prebuilt, signed Android APK from [GitHub Releases](https://github.com/nghiadepzai01011969-spec/tiktok-tv-admin-app/releases/latest) (`TikTokTV-Admin.apk`).

## Features
- Dark TikTok TV theme (`#0a0a0d`, `#fe2c55`, `#25f4ee`) with matching dark status & navigation bars
- Native Android `WebView` wrapping the live TikTok TV Mobile Admin panel (`https://nghiadepzai01011969-spec.github.io/tiktok-tv/admin.html`) with JavaScript & DOM storage enabled
- Pull-to-refresh (`SwipeRefreshLayout`) & top loading progress indicator
- Hardware Back button navigation (`webView.canGoBack()` + double-back to exit)
- Smart external link handling (GitHub / Google Drive / external links open cleanly in the system browser)
- Dedicated dark offline / error fallback screen with Retry button
- Minimal permissions: `INTERNET` and `ACCESS_NETWORK_STATE` only
- Supports Android 6.0+ (API 23 – API 34)

## Build from Source
Requires JDK 17, Android SDK (API 34), and Gradle 8.7:
```bash
gradle assembleDebug
```
The signed installable APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.
