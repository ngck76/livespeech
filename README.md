# PolyVoice Live v1.1 — Android APK Build Package

## What Was Fixed in v1.1
- **Dual-Engine Microphone Capture**: Android WebView often blocks or lacks `SpeechRecognition`. PolyVoice Live now automatically falls back to native `MediaRecorder` audio capture streamed directly to `gemini-2.5-flash` multimodal audio when Web Speech is unavailable, plus clear on-screen status alerts when tapping Start.

## Two Ways to Get Your Installable `.apk` File (No Local Android Studio Required)

### Method 1: Zero-Setup Cloud Build via GitHub Actions (Recommended)
1. Create a free repository on GitHub and upload all files from this ZIP.
2. Go to the **Actions** tab in your GitHub repository and run **Build Android APK**.
3. Once finished (~2 minutes), download **`PolyVoice-Live-debug-apk`** (`app-debug.apk`) and install it directly on your Android phone.

### Method 2: No-Code APK Wrapper via PWABuilder
1. Drag and drop the `www/` folder onto [Netlify Drop](https://app.netlify.com/drop) to get a live `https://...` URL.
2. Paste that URL into [Microsoft PWABuilder](https://www.pwabuilder.com/) and click **Package for Stores > Android** to download a ready-to-install `.apk` file immediately.
