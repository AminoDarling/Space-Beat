# Space Beat → APK

## Option A: GitHub (no Android Studio needed)
1. Create a new GitHub repo and upload everything in this folder (keep the .github folder).
2. Open the repo's Actions tab → "Build APK" → wait ~3-5 minutes.
3. Open the finished run, download the `space-beat-apk` artifact, unzip, and install app-debug.apk on your phone
   (allow "install unknown apps" when asked).

## Option B: Locally (needs Node 18+, JDK 17, Android SDK)
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk
(Add android:screenOrientation="sensorLandscape" to the <activity> in AndroidManifest.xml for landscape.)
