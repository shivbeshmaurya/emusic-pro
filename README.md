# 🎵 EMusic Pro

An offline music & video player for Android with an encrypted Private Vault, a built-in browser with download manager, an equalizer and synced lyrics. Built with Flutter.

## ⬇️ Download
Download the latest `EMusicPro-arm64.apk` from the **[Releases](../../releases)** page and install it
(for very old 32-bit phones use `EMusicPro-armv7.apk`).
You may need to allow "Install unknown apps". Works on Android 5.0 and above.

## ✨ Features
- 🎧 Finds all songs and videos on your phone automatically, with background playback and lock-screen controls
- 🎚️ Equalizer, bass boost, visualizer
- 📝 Synced lyrics (online lyrics are off by default - you turn them on)
- ❤️ Playlists, likes, backup / restore
- 🎬 Video player: Picture-in-Picture, double-tap seek, swipe to seek, speed control, subtitles
- 🔒 Private Vault: AES-256 encryption, PIN, fingerprint, recovery questions, screenshot blocking
- 🌐 Built-in browser + download manager (resume after pause, send straight to the Vault)
- 📱 Home-screen widget
- 📲 Share card with a QR code so friends can download the app

## 🔐 Privacy
- Your data stays on your phone - no account and no server
- Vault files are encrypted. If you forget both your PIN and your recovery answers, the files cannot be recovered
- When online lyrics are turned on, only the song title and artist are sent
- Downloading from YouTube-type sites is blocked (it is against their terms)

## 🛠️ Building
Open the `Actions` tab -> **Build APK** -> **Run workflow**. Or create a tag such as `v1.0` and the APK will be attached to a Release.
The source code is in the `src/` folder.

**First-time signing setup** (so that every new APK installs over the previous one): repo -> Settings -> Secrets and variables -> Actions ->
create `KEYSTORE_BASE64` and `KEYSTORE_PASSWORD`. Never put the key file in the repository.

## 📞 Contact
**Entrepreneurs Web Studio** · App, website and game development
✉️ entrepreneurswebstudio@gmail.com

## 📄 License
All rights reserved. Copying or redistributing without permission is not allowed.
