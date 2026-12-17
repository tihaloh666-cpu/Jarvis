app/src/main/AndroidManifest.xml
    app/src/main/java/com/example/jarvis/MainActivity.kt
    app/src/main/java/com/example/jarvis/Plugin.kt
    app/src/main/java/com/example/jarvis/PluginManager.kt
    app/src/main/res/layout/activity_main.xml
    app/build.gradle.kts
    build.gradle.kts 
    settings.gradle.kts
    gradle.propertiesname: Build APK
on: [push, workflow_dispatch]
jobs:
  build:<img width="960" height="960" alt="1000002750" src="https://github.com/user-attachments/assets/c991abe8-836d-4cd2-975e-f0e1e06b26b6" />

    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: android-actions/setup-android@v3
      - run: chmod +x ./gradlew
      - run: ./gradlew assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: jarvis-apk
          path: app/build/outputs/apk/debug/app-debug.apk
