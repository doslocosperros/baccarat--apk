# Baccarat (offline APK)

Free, play-money Punto Banco baccarat for Android. Fully offline: the app declares no INTERNET permission.

- Game: `app/src/main/assets/index.html` (single file, plain JS)
- Wrapper: `app/src/main/java/com/funfacts/baccarat/MainActivity.java` (WebView)
- Rules: 8-deck shoe, standard third-card rules. Player 1:1, Banker 0.95:1, Tie 8:1, Player/Banker push on tie.

- **Learning mode:** toggle at the top. Explains the opening hand, each third-card decision, the payout maths and house edge per bet. The setting is remembered.

## Build
Needs JDK 17+, Gradle 8.7+ and the Android SDK (platform 34, build-tools 34).

    gradle assembleDebug

APK: `app/build/outputs/apk/debug/app-debug.apk` (debug-signed, for sideloading).

Prebuilt APKs are not stored in Git. Download one from the repository's **Releases** page (push a `v*` tag to publish), or from the latest **Actions** run's artifacts.

## Releases

Binaries are not committed. Push a tag such as `v1.0.0` and the workflow attaches a debug-signed APK (sideload only) to a GitHub Release. For a Play Store build, add release signing, R8 and `targetSdk 36` first (see the vibe-course Module 7 recipe).
