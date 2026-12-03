# JARVIS NEXUS — Motorola G85 / Android 16

A native Kotlin + Jetpack Compose starter project using a cyan-blue sci-fi interface.

## Included
- Native Android interface (not a WebView wrapper).
- Microphone permission and wake phrase detection for **"Jarvis" while the app is active**.
- Android speech recognition and text-to-speech replies.
- Gemini 2.5 Flash REST integration.
- Google search in the browser.
- Launch shortcuts for popular apps plus label-based lookup of other launchable apps installed on the phone, and Android Settings.
- WhatsApp/SMS message confirmation dialog before opening the target messaging app.
- Manual text command entry.

## Build on a computer
1. Install Android Studio (current stable) and Android SDK Platform 36.
2. Extract this ZIP.
3. Open the `JARVIS_NEXUS_Motorola_G85` folder in Android Studio.
4. Allow Gradle sync to finish.
5. Connect your Motorola G85 with USB debugging enabled, or use wireless debugging.
6. Press Run. Android will ask for microphone permission when you activate voice mode.

## Build directly on your phone
Android Studio is not available as a normal Android phone app. To build on the phone, use a trusted Android Gradle build environment that supports Kotlin/Gradle projects, or build the APK on a computer and transfer it to the phone. This ZIP is the source project, not a prebuilt APK.

## Gemini setup
1. Create a Gemini API key in Google AI Studio.
2. Open JARVIS NEXUS → Configure.
3. Paste the key and save.
4. Ask a general question to test Gemini.

Security: the key is stored in this app's private preferences on this phone. A key inside a client app can still be extracted by someone who can inspect the app. Do not publish or distribute an APK containing your personal key. For a public release, put Gemini behind a secured backend or use Firebase AI Logic with App Check.

## Voice activation limitations
- Tap ACTIVATE while JARVIS is open, grant microphone permission, then say "Jarvis" followed by a command.
- This starter keeps recognition active only while the app's listening mode is running. It is not a true always-on, boot-starting hotword engine.
- Android restricts background microphone foreground services. Standard Android SpeechRecognizer is not intended for continuous recognition and may depend on network services. See Android's official docs:
  - https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start
  - https://developer.android.com/reference/android/speech/SpeechRecognizer
- For a production-grade background wake word, integrate a dedicated on-device hotword engine and implement the appropriate user-visible foreground-service flow. Availability and battery impact depend on the device and Android policies.

## Messaging safety
JARVIS does not silently send messages. It shows a confirmation dialog, opens WhatsApp or the SMS app with a prepared message, and the user must review and press Send inside that app.

## Current command examples
- "Jarvis, open WhatsApp"
- "Jarvis, open YouTube"
- "Jarvis, search for space news"
- "Jarvis, what time is it?"
- "Jarvis, send WhatsApp to 919876543210 saying I will be late"
- "Jarvis, send SMS to 919876543210 saying I am on my way"
- Ask any general question after adding the Gemini key.

## Notes
This is a starter source project. Test it on the Motorola G85 and adjust package names for apps installed on your device. It does not have permission to read all notifications, contacts, files, or other apps' private data.


## Build an APK on GitHub (no Android Studio required on your phone)
1. Create a **private** repository on GitHub.
2. Extract this ZIP and upload the **contents** of the `JARVIS_NEXUS_Motorola_G85` folder to the repository root (including the hidden `.github` folder).
3. Open the repository's **Actions** tab.
4. Select **Build JARVIS NEXUS APK** and choose **Run workflow**. A push to the `main` branch also starts a build.
5. When the run finishes, open it and download the `JARVIS-NEXUS-debug-APK` artifact.
6. Extract the artifact and install `app-debug.apk` on your Motorola G85.

The workflow installs Java 17, Android SDK 36 and Gradle 8.13 in GitHub's hosted build environment. This project ZIP does not include a Gradle wrapper; the workflow installs Gradle directly.

**Important:** This is a debug APK. It is not signed for Play Store release. Do not put a Gemini API key in GitHub, source code, workflow files, or a public repository. Add your key privately inside the installed app. A key embedded in a client app is not fully protected.
