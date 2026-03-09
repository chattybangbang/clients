# ChattyBangBang — Client Builds

This repository hosts client builds for [ChattyBangBang](https://github.com/chattybangbang/chattybangbang), a real-time chat and collaboration app.

> No BS just comms.

## Android

### Requirements

- Android device (physical or emulator)
- Android 8.0 (Oreo) or later
- Allow installation from unknown sources enabled

### Installation

1. **Enable unknown sources** on your device:
   - Go to **Settings → Security** (or **Settings → Apps & notifications → Special app access → Install unknown apps**)
   - Enable installs from your browser or file manager

2. **Download the APK** from the [Releases](https://github.com/chattybangbang/clients/releases) page:
   - For the latest build, download `chattybangbang-preview.apk` from the most recent release
   - Or grab a specific version by its commit SHA

3. **Open the downloaded APK** and tap **Install** when prompted

4. Once installed, open **ChattyBangBang** and sign up or log in

### Permissions

The app will request the following permissions at runtime:

- **Microphone** — required for voice and video calls

## Notes

- Builds connect to the production server at `https://chatty.bcoffield.me`
- These are preview/pre-release builds built directly from the `main` branch
- iOS builds are not yet available
