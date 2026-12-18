# ARCHIVE X

## Build the debug APK
**GitHub (no Android Studio):** push this folder to a GitHub repo (branch `main`). Actions > "Build APK" > download `ArchiveX-debug-apk`.
**Android Studio:** open the folder (JDK 17), sync, Build > Build APK(s).

## Build a signed release APK
1. Create a key: `keytool -genkey -v -keystore archivex.jks -keyalg RSA -keysize 2048 -validity 10000 -alias archivex`
2. Create `keystore.properties` in the project root (it is git-ignored):
```
storeFile=archivex.jks
storePassword=YOUR_PASSWORD
keyAlias=archivex
keyPassword=YOUR_PASSWORD
```
3. Run `gradle assembleRelease` (or `./gradlew`). Output: `app/build/outputs/apk/release/app-release.apk`.
Without `keystore.properties` the release build is unsigned and cannot be installed.

## Online music (Jamendo)
1. Register free at https://devportal.jamendo.com and create an app to get a **client ID**.
2. In ARCHIVE X: Settings > Online music > paste the client ID > Save.
3. Search now shows an "Online" section. Only tracks Jamendo marks as streamable are listed.
No key is stored in the code.

## Lyrics
Lyrics come from LRCLIB (https://lrclib.net), free, no key. They are cached on device.
