# GolfBallFinder - Android (Kotlin)
This is a starter Android project that uses CameraX + TensorFlow Lite (Task Library) to detect golf balls in camera frames and draw overlays.

IMPORTANT:
- This ZIP contains **source code only**, **no compiled APK**.
- You must add a TensorFlow Lite object-detection model named `detect.tflite` to `app/src/main/assets/`.
- To build an APK you need Android Studio (Windows/Mac/Linux) or a CI/cloud build that supports Android.

Quick steps to build:
1. Open Android Studio on a computer.
2. Import this project folder.
3. Add your `detect.tflite` into `app/src/main/assets/`.
4. Sync Gradle and run on a physical Android device.

If you only have a mobile phone, I can:
- Help you export the project to a cloud builder (instructions), or
- Prepare a small React Native or web-based alternative that might be easier to deploy from phone.
