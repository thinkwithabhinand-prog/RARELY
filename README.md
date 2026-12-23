# RARELY — Android project (v1.0)

Offline single-player rare-answer trivia game. 10 questions per round, 25 seconds per question, curated answer pools and heuristic rarity points, local personal-best storage.

## Build APK
Open this folder in Android Studio (Hedgehog or newer), allow Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**. The APK will be under `app/build/outputs/apk/debug/`.

Requirements: Android Studio, JDK 17, Android SDK Platform 35, Android Gradle Plugin 8.7.3.

## Notes
- No network permission is requested; the game runs from a bundled local HTML file.
- Rarity scores in v1 are curated estimates, not live population statistics.
- The first version uses a fixed curated answer pool. Answers outside the pool are currently marked invalid; expand `BANK` in `app/src/main/assets/index.html` to add accepted answers.
