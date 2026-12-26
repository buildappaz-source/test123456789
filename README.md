# test123456789

Generated with **Compose Live Studio** — pure Kotlin & Jetpack Compose Material 3 (no XML layouts).

## Local Build

Make sure JDK 17, Android SDK (`ANDROID_HOME`), and Gradle 8.7+ are installed, then run:

```bash
gradle assembleDebug
```

The generated APK will be at: `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions CI Build

This project includes `.github/workflows/android-build.yml` which automatically installs JDK 17, Android SDK, and Gradle, builds the debug APK, and uploads it as an artifact on every push to `main` or manual dispatch.
