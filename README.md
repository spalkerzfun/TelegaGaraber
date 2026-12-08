# KvantSA Android

Sanitized Android client. GitHub Actions builds a downloadable debug APK; no local Android Studio or SDK is needed.

Open **Actions → Build KvantSA APK**, select the latest successful run, and download the `KvantSA-APK` artifact.

The app bundles its interface locally. Chat, speech, transcription and Live mode require an HTTPS API server configured inside the app. No Gemini key, user database, IP list, or local configuration is included in this repository or APK. Keep `GEMINI_API_KEY` on your own server only.
