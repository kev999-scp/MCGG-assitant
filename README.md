# MCGG Assistant

Android floating companion for Magic Chess: Go Go. Dark overlay interface with manual strategy notes and a gold calculator.

## Build APK with GitHub Actions

1. Push this project to a GitHub repository on the `main` branch.
2. Open the repository's **Actions** tab.
3. Select **Build Android APK**.
4. Tap **Run workflow** or wait for a push build to finish.
5. Open the completed workflow run and download the `MCGG-Assistant-debug-apk` artifact.
6. Extract the artifact ZIP to get `app-debug.apk`.

## Local Android build

Requires JDK 17, Android SDK Platform 35, and Gradle 8.9:
```bash
gradle --no-daemon assembleDebug
```

APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## Current capabilities

- Draggable floating bubble.
- Overlay panel with Strategy, Synergy, Gold, Items, and Counter tabs.
- Manual strategy notes and remaining-gold calculator.

This is a manual companion app. It does not inspect or modify the game's process, memory, files, network traffic, or match state. Live game data integration is not included.

## Tech stack

- Kotlin
- Android SDK
- Android Gradle Plugin 8.7.3
- Gradle 8.9
- GitHub Actions

## License

No license has been selected yet. Add a license before granting reuse permissions.
