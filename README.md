# UNIVERSAL MUSIC

A free Android local-music player starter project with a premium dark Compose interface.

## Current build scope
- Scans audio files stored on the device (runtime permission required).
- Plays local tracks with AndroidX Media3 ExoPlayer.
- Basic playback UI and Android system Equalizer effect attachment.
- Android 8+ (minSdk 26), designed to build for Android 14 devices such as Motorola G13.
- GitHub Actions workflow builds a debug APK and uploads it as an artifact.

## Important limitations
This starter does **not** include a licensed global streaming catalogue. Apple Music, Spotify and YouTube Music tracks cannot simply be aggregated into a third-party app for free; each provider requires its own approved API, playback rights and often user authentication/subscription. Add only sources whose terms explicitly allow playback.

Dolby Atmos is not synthesized by this app. On compatible phones, content, codecs and output devices, Android/OEM audio processing may provide spatial/Atmos playback. The app currently uses ordinary Media3 playback and does not guarantee Atmos passthrough or Atmos certification. The Android Equalizer effect is device-dependent and may not be available for every audio route.

The current equalizer button attaches the Android system Equalizer effect to the active audio session; a full custom 10-band slider UI is a follow-up implementation and device support varies.

## Build locally
1. Open this folder in Android Studio.
2. Use JDK 17 and Android SDK 35.
3. Let Gradle sync.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install `app/build/outputs/apk/debug/app-debug.apk`.

## Build using GitHub Actions from a phone
1. Create a GitHub repository and upload all project files (not the outer ZIP).
2. Open the **Actions** tab and enable workflows if GitHub asks.
3. Select **Android Debug APK** and tap **Run workflow**.
4. Wait for the workflow to finish successfully.
5. Open the completed run, scroll to **Artifacts**, and download `universal-music-debug-apk`.
6. Extract the downloaded artifact ZIP and install the APK. Android may ask you to allow installs from your browser/file manager.

## Package
`com.universalmusic.app`
