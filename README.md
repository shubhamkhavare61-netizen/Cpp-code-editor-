# C++ Editor (Android app)

VS Code-style C++ editor. The editor UI runs in a WebView; Run compiles
your code with clang++ inside Termux and shows the output.

## 1. Build the APK (pick one)
A) Android Studio: open this folder, let Gradle sync, then Build > Build APK(s).
   The APK is at app/build/outputs/apk/debug/app-debug.apk
B) No Android Studio: upload the CONTENTS of this folder to a new GitHub repo
   (the .github folder and gradlew must be at the repo root). Open the Actions
   tab, run "Build APK", then download the "cpp-editor-apk" artifact.
C) Command line (Android SDK installed): ./gradlew assembleDebug

## 2. One-time phone setup
1. Install Termux from F-Droid (not the Play Store version).
2. In Termux run:
   pkg update && pkg install clang
   mkdir -p ~/.termux && echo "allow-external-apps=true" >> ~/.termux/termux.properties
3. Install the APK. Then Settings > Apps > C++ Editor > Permissions:
   allow "Run commands in Termux environment".
4. Open Termux once (then you can close it), open C++ Editor, write code, tap Run.

Limits: 5 s run time. The stdin box feeds cin.
