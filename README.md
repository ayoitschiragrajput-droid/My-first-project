# AyoLetsLearn — Android project

A native Android starter app built with Kotlin + Jetpack Compose. It includes a dark/lime UI, daily vocabulary, vocabulary recall quiz, phrase lessons, sentence patterns, idioms, a listen-and-repeat screen using Android TextToSpeech, and locally saved streak/progress.

## Build an APK
1. Install Android Studio (latest stable) on a computer.
2. Open this `AyoLetsLearn` folder in Android Studio.
3. Allow Gradle sync and install Android SDK 35 if prompted.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio creates the APK under `app/build/outputs/apk/debug/`.
6. Transfer that APK to your Android phone and install it. Android may ask you to allow installation from that source.

## Current scope
This is a native Android project, not a browser page. Speech playback uses the device's built-in TextToSpeech engine. The included lessons and quizzes work offline. Live AI tutoring, cloud sync, notifications, and speech-recognition scoring are not connected in this first build.
