# How to Build the Real APK on GitHub (No PC Needed)

1. Extract this ZIP.
2. Create a new repository on **github.com** (from your phone or PC).
3. Upload all files & folders (including `.github/workflows/build-apk.yml`).
4. Open the **Actions** tab → click **Build Sunset Grove 2004 APK** → **Run workflow**.
5. After ~2 minutes, download **SunsetGrove2004-APK** (`app-debug.apk`) and install it on your Android phone!

Notice: The workflow automatically downloads `three.min.js` into `app/src/main/assets/www/` and rewrites `index.html`, so the generated APK works **100% offline without Wi-Fi**!
