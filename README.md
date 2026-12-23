# Pulse Music

A customisable, ad-free Android music player with a Nothing-inspired monochrome style and optional liquid-glass styling.

## Current release scope
- Play audio files selected by the user from device storage.
- Play / pause, previous / next, seek bar, queue.
- Customisable accent colour and visual style.
- No advertising SDKs or ad tracking.
- Android APK build through GitHub Actions.

**Music catalogue note:** This project does not bundle copyrighted music or scrape Spotify/other streaming services. A global on-demand catalogue requires licences and an authorised music provider. The initial version plays files the user has access to.

## Build an APK

1. Create a GitHub repository named `PulseMusic` (or any name).
2. Upload the contents of this folder to the repository root.
3. Open **Actions** and enable workflows if GitHub asks.
4. Run **Build Android APK** from the Actions tab, or push to `main`.
5. Download `app-debug.apk` from the workflow run's **Artifacts** section.
6. For public distribution, create a GitHub Release and attach the APK.

The workflow uses Gradle and Android SDK. GitHub-hosted Ubuntu runners provide the build environment.

## Build locally
Open this folder in Android Studio (recent stable version), let Gradle sync, then select:
**Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Permissions and privacy
The app uses Android's Storage Access Framework picker. Users explicitly select audio files; the app does not request broad storage access. No account or analytics service is included.

## Customisation
Open **Settings** in the app to switch between:
- Nothing mode: monochrome controls and red accent.
- Liquid Glass: translucent-looking panels and soft highlights.
- Accent colour: red, cyan, violet, green, or amber.
