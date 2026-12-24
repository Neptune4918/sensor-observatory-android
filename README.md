# Sensor Observatory Android

Android Tauri application for the PIC16F18325 sensor observatory.
The separate Windows application is available at
https://github.com/Neptune4918/sensor-observatory-tauri.

## Android build

Install Android Studio with the Android SDK Platform, Platform-Tools, Build
Tools, Command-line Tools, and NDK (Side by side). Set `JAVA_HOME` to Android
Studio's bundled `jbr`, `ANDROID_HOME` to the SDK root, and `NDK_HOME` to the
installed NDK. Install the Rust target for your Android device, then run:

```powershell
npm install
rustup target add aarch64-linux-android
npm run tauri android dev
```

Build an APK/AAB with:

```powershell
npm run tauri android build
```

The Android interface is in `src/index.html`; it automatically scans for a
CP2102 adapter and asks for USB permission when connecting. An idle serial
connection waits up to 30 seconds for data without treating silence as a
disconnect. Test USB-UART with a physical Android device and a USB-OTG adapter.
CSV export opens Android's system save picker so you can choose where to store
the file.

Release APKs must be signed with a release key before they can be installed.
Keep the signing key and credentials outside the repository and back them up
securely: future updates must be signed with the same key.

## Serial protocol

- CP2102 USB-UART
- 115200 baud
- 8 data bits
- no parity
- 1 stop bit
