# 🎵 EMusic Pro

An offline music and video player for Android with an encrypted Private Vault, a built-in browser with a download manager, an equalizer and synced lyrics. Built with Flutter.

**Developer:** Lifecoach Shivbesh - Founder of Entrepreneurs Web Studio

## ⬇️ Download
Download the latest `EMusicPro-arm64.apk` from the **[Releases](../../releases)** page and install it
(for very old 32-bit phones use `EMusicPro-armv7.apk`).
You may need to allow "Install unknown apps". Works on Android 5.0 and above.

## 📱 App layout
Bottom tabs, in this order:

| Tab | What is inside |
|---|---|
| **Videos** | All videos with thumbnails and duration, or grouped by **Folders** |
| **Music** | **Songs**, **Artists**, **Albums**, **Playlists** (chips at the top) |
| **Library** | My Library (Liked, Recent, Most played, Weekly Wrap) · Browse & Manage (Folders, Private Vault, Recycle bin) · Smart Playlists · Playlists · Tools (Equalizer, My Profile) · Backup |
| **Browser** | Built-in browser with Google and YouTube shortcuts and a download manager |

The app opens on the Videos tab.

## ✨ Features
- 🎧 Finds all songs and videos on your phone automatically (and again whenever you return to the app), with background playback and lock-screen controls
- ✅ **Multi-select** for songs and videos: long-press an item or tap the checklist icon, then select all, add to playlist, play, add to queue, like, share or delete
- 🗑️ **Recycle bin** (temporary delete with UNDO and Restore) and **permanent delete**
- 🎬 Video player: thumbnails in the list, resume where you stopped, Picture-in-Picture, double-tap seek, swipe to seek, speed control, subtitles
- 🎚️ Equalizer, bass boost, visualizer (the equalizer is switched off automatically on phones that do not support it)
- 📝 Synced lyrics (online lyrics are off by default - you turn them on)
- ❤️ Playlists (reorderable), likes, smart playlists, weekly Wrap card with your photo and name
- 💾 Backup / restore, plus an automatic weekly backup on the phone
- 🔒 Private Vault: AES-256 encryption, PIN, fingerprint, recovery questions, screenshot blocking
- 🌐 Built-in browser + download manager (resume after pause, send straight to the Vault)
- 📱 Home-screen widget
- 📲 Share card with a QR code so friends can download the app

## 🗑️ Recycle bin and delete - how it works
- **Move to Recycle bin** hides the item from the app (library, playlists, queue). The file stays on the phone, so it still shows in other apps. You get an UNDO button, and you can restore it later from *Library → Recycle bin*.
- **Delete permanently** removes the file from the phone for good. On Android 11+ the system may ask you to confirm deleting files that belong to other apps.
- Items that stay in the bin for over 30 days are offered for deletion (nothing is deleted automatically).

## 🔐 Privacy
- Your data stays on your phone - no account and no server
- Vault files are encrypted. If you forget both your PIN and your recovery answers, the files cannot be recovered
- When online lyrics are turned on, only the song title and artist are sent
- Downloading from YouTube-type sites is blocked (it is against their terms)

## 🛠️ Building the APK (GitHub Actions)
1. Upload the source zip (for example `EMusicPro_source_v16.zip`) to the **root** of the repository. If several zips exist, the workflow opens the one with the highest version number.
2. Put `build-apk.yml` at `.github/workflows/build-apk.yml`.
3. Open **Actions → Build APK → Run workflow** (turn on `no_shrink` only if songs/videos fail to play or the app crashes). Or create a tag such as `v1.0` and the APKs are attached to a Release.
4. Download the `EMusicPro-apk` artifact when the run finishes (about 10-20 minutes).

**First-time signing setup** (so that every new APK installs over the previous one): repo → Settings → Secrets and variables → Actions →
create `KEYSTORE_BASE64` and `KEYSTORE_PASSWORD` (key alias `emusic`). Never put the key file in the repository.

See `BUILD_NOTES.md` for the Gradle settings and the test checklist, and `CHANGELOG.md` for what changed in each version.

## 🧰 Troubleshooting
| Problem | What to do |
|---|---|
| Song stays at 0:00 and the crash log mentions the Equalizer | Close the app completely and open it again. The equalizer is turned off for that phone and playback works |
| Sound comes only from the bottom speaker | Check the phone's Sound settings (Dolby / stereo speakers). Mono recordings may also play from one speaker. Compare with another player app |
| Video thumbnail shows a plain icon | The phone cannot decode a frame of that format; the video still plays |
| A file cannot be deleted permanently | Android refused the request; try again and confirm the system dialog |
| Build fails | Open the failed step in Actions and send the last 30 lines of its log |

## 📁 Project layout
```
.github/workflows/build-apk.yml   CI workflow that builds the APKs
src/lib/                          Dart code (main.dart, store.dart, video_page.dart, trash_page.dart, ...)
src/android/                      MainActivity.kt, AndroidManifest.xml, widget and resources
src/assets/                       Logo and icon
BUILD_NOTES.md                    Build settings and test checklist
CHANGELOG.md                      Version history
```

## 📞 Contact
**Entrepreneurs Web Studio** · App, website and game development
✉️ entrepreneurswebstudio@gmail.com

## 📄 License
All rights reserved. Copying or redistributing without permission is not allowed.
