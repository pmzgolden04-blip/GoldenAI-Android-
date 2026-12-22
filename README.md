# Golden AI Android wrapper

This Android project wraps the existing Golden AI web interface in a WebView and loads the supplied HTML from the app assets. It uses the new crowned-G launcher icon.

## Build

Open this folder in Android Studio with JDK 17 and Android SDK Platform 35, then build `:app:assembleDebug`.

Or push the project to a GitHub repository and run the included **Build Golden AI APK** workflow. Download the `Golden-AI-debug-apk` artifact from the Actions run.

## Before Palm Store submission

The generated debug APK is for testing only. A release build must be signed with a securely stored release key. Test chat/backend connectivity, navigation, device compatibility, privacy disclosures, and store policy requirements before submission. The web app's existing Cloudflare backend remains external and must stay available.
