NEON DISTRICT — PHONE-ONLY APK BUILD

This is an Android Studio project with a GitHub Actions cloud build workflow.
You do not need Android Studio or a PC to build the debug APK.

WHAT YOU NEED
- An Android phone and internet connection
- A GitHub account

STEPS
1. Download and extract this ZIP on your phone.
2. Open github.com in Chrome and sign in.
3. Create a new PUBLIC repository named NeonDistrict (or use a private repository if your GitHub Actions plan allows it).
4. Upload the CONTENTS of this extracted folder to the repository root. Keep the .github/workflows/build-apk.yml file and its folders.
   Tip: In GitHub mobile web, use the repository's Add file > Upload files option. If selecting folders is not supported, upload files in batches and preserve the .github/workflows path.
5. Open the repository's Actions tab.
6. Select "Build Neon District APK", then choose "Run workflow" if it has not started automatically.
7. Wait for the workflow to finish successfully.
8. Open the completed workflow run, scroll to Artifacts, and download "Neon-District-debug-APK".
9. Extract the downloaded artifact ZIP. Tap app-debug.apk and approve Android's install prompt if asked.

TECH NOTES
- The workflow uses Java 17, Gradle 8.9, and Android Gradle Plugin 8.7.3.
- The APK is a debug build, suitable for testing on your own phone. It is not a signed release build for Play Store distribution.
- The game loads Three.js and post-processing modules from jsDelivr, so internet access is needed when playing.
- This is a WebView-wrapped game prototype; it is not a native 3D engine port.
