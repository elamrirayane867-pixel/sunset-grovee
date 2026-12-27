# Build Sunset Grove 2004 APK

1. Open this folder in Android Studio (JDK 17 + Android SDK 34).
2. Wait for Gradle sync.
3. Run **Build > Build Bundle(s) / APK(s) > Build APK(s)** (or `gradle assembleDebug`).
4. Install `app/build/outputs/apk/debug/app-debug.apk` on your Android phone.

For 100% offline play, place `three.min.js` (r128) into `app/src/main/assets/www/three.min.js` and update the `<script>` tag in `index.html` to `src="three.min.js"`.
