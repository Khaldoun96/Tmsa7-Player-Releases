<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="assets/compact.png">
  <img src="assets/hero.png" width="100%" alt="Tmsa7 Player — browse live TV, movies and series on your TV, computer, phone or tablet">
</picture></p>

<p align="center"><strong>Free on all six platforms.</strong><br>
Bring your own media. No Tmsa7 account or activation fee.</p>

<p align="center"><a href="SETUP.md">First launch</a> · <a href="TROUBLESHOOTING.md">Troubleshooting</a> · <a href="SUPPORT.md">Get help</a></p>

## Downloads

Choose **Get app** for the installer or **Guide** for step-by-step help. Samsung and LG TVs require Developer Mode.

<table>
<thead><tr><th align="left" width="365">Device</th><th width="242">Setup</th><th width="242">Get&nbsp;app</th></tr></thead>
<tbody>
<tr><td><strong>Samsung TV</strong><br>Tizen · 1.7.33</td><td align="center"><a href="guides/samsung.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Samsung TV installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-samsung.wgt"><picture><source media="(max-width: 500px)" srcset="assets/wgt-small.png"><img src="assets/wgt.png" width="94" alt="Download Samsung TV WGT"></picture></a></td></tr>
<tr><td><strong>LG TV</strong><br>webOS · 1.4.18</td><td align="center"><a href="guides/lg.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="LG TV installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-lg.ipk"><picture><source media="(max-width: 500px)" srcset="assets/ipk-small.png"><img src="assets/ipk.png" width="94" alt="Download LG TV IPK"></picture></a></td></tr>
<tr><td><strong>Windows</strong><br>x64 · 2.18.20</td><td align="center"><a href="guides/windows.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Windows installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-windows.exe"><picture><source media="(max-width: 500px)" srcset="assets/exe-small.png"><img src="assets/exe.png" width="94" alt="Download Windows EXE"></picture></a></td></tr>
<tr><td><strong>Android Mobile</strong><br>Touch · 1.2.12</td><td align="center"><a href="guides/android.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Android Mobile installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-android.apk"><picture><source media="(max-width: 500px)" srcset="assets/apk-small.png"><img src="assets/apk.png" width="94" alt="Download Android Mobile APK"></picture></a></td></tr>
<tr><td><strong>Android TV</strong><br>Google TV · 2.10.18</td><td align="center"><a href="guides/android-tv.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Android TV installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-android-tv.apk"><picture><source media="(max-width: 500px)" srcset="assets/apk-small.png"><img src="assets/apk.png" width="94" alt="Download Android TV APK"></picture></a></td></tr>
<tr><td><strong>Fire TV</strong><br>Fire OS · 1.0.21</td><td align="center"><a href="guides/fire-tv.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Fire TV installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-fire-tv.apk"><picture><source media="(max-width: 500px)" srcset="assets/apk-small.png"><img src="assets/apk.png" width="94" alt="Download Fire TV APK"></picture></a></td></tr>
</tbody>
</table>

[Release notes](CHANGELOG.md) · [Check a download (optional)](VERIFY.md)

<details>
<summary><strong>Which installer do I need?</strong></summary>

- **Samsung** needs a WGT signed for your TV. The guide covers setup from a phone or computer.
- **LG** needs the IPK and an active Developer Mode session. Extend the session before it expires.
- **Windows x64** only needs the EXE. Open it from Downloads. This build is self-signed. Stop if Windows blocks setup or warns about the publisher. Keep system protections enabled.
- **Android** has three distinct APKs. Use Mobile for touch, Android TV for Google TV and Android TV remotes, and Fire TV for Android-based Fire OS. Vega OS cannot install APKs.

Skip the automatic **Source code** archives in Releases. They contain this repository’s guides and artwork. The six installers are separate attachments.

Windows uses [FFmpeg](https://ffmpeg.org/) under the [LGPL v2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). [FFmpeg source and build files](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/FFmpeg-source-electron-45.8.3.zip) are available separately.

</details>

## First launch

Tmsa7 Player starts with an empty library. You supply your own authorized media. No channels, playlists or subscriptions are included.

1. Choose **Xtream Codes**, **M3U URL** or **Stalker / MAG**. On Windows you can also open a folder of local videos.
2. [Add your source](SETUP.md) directly on your device. Keep your credentials and playlist URL private.
3. Pick **Live TV**, **Movies** or **Series**. Available sections depend on your source.

![Example film library showing categories, search and favorites](assets/samsung-catalog.jpg)

*Sample library with fictional titles. Each installation guide includes a short video tour.*

## Updates and support

**Coming from the first release?** Install your [edition](#downloads) once over the existing copy. Keep the same installation identity and signing key on Samsung.

All six editions now check GitHub automatically. Open **Settings** to check immediately or see progress. Windows, Android and Fire TV download a verified installer for your edition and wait for you to select **Install update**. On a metered Android connection, choose **Download update** to start. Samsung and LG show a QR code for the matching file when an update is available. Follow your TV guide to finish.

- [Fix a playback or installation problem](TROUBLESHOOTING.md)
- [Report a bug or suggest a feature](SUPPORT.md)
- [Report a security issue privately](SECURITY.md)

---

**By Tmsa7** · Free to use on all six platforms. The application source stays private.

[Privacy](PRIVACY.md) · [Project](PROJECT.md) · [Usage and licenses](NOTICES.md)
