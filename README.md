<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="assets/compact.png">
  <img src="assets/hero.png" width="100%" alt="Tmsa7 Player for IPTV and Jellyfin on your TV, computer, phone or tablet">
</picture></p>

<p align="center"><strong>A free IPTV and Jellyfin player for six platforms.</strong><br>
Connect your <a href="SETUP.md#connect-jellyfin">Jellyfin library</a>, your IPTV service or both. Browse them together or keep them separate.<br>
Resume movies and series, download subtitles and adjust timing with <a href="SETUP.md#subtitles-and-timing">Auto-sync</a> or manual controls.<br>
No channels, media or subscriptions are included.</p>

<p align="center"><a href="SETUP.md">First launch</a> · <a href="TROUBLESHOOTING.md">Troubleshooting</a> · <a href="SUPPORT.md">Get help</a> · <a href="#support-tmsa7">☕ Support Tmsa7</a></p>

## Downloads

**[Android Mobile](guides/android.md#player-controls)** · Browse in portrait or landscape. Lock the controls, use picture-in-picture or listen with the screen off.

**[Android TV & Google TV](guides/android-tv.md#install-with-your-remote)** · Enter **3431916** in Downloader by AFTVnews and select **Go**.<br>
**[Samsung TV](guides/samsung.md)** · Find **Tmsa7 Player** in Apps2Samsung or TV-Store. [Update with the remote](guides/samsung.md#update-an-existing-copy) · [Automatic updates](guides/samsung.md#automatic-updates)

Samsung and LG require Developer Mode. Start with the guide for your TV.

<table>
<thead><tr><th align="left" width="365">Device</th><th width="242">Guide</th><th width="242">Get&nbsp;app</th></tr></thead>
<tbody>
<tr><td><strong>Samsung TV</strong><br>Tizen · 3.1.3</td><td align="center"><a href="guides/samsung.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Samsung TV installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-samsung.wgt"><picture><source media="(max-width: 500px)" srcset="assets/wgt-small.png"><img src="assets/wgt.png" width="94" alt="Download Samsung TV WGT"></picture></a></td></tr>
<tr><td><strong>LG TV</strong><br>webOS · 3.1.3</td><td align="center"><a href="guides/lg.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="LG TV installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-lg.ipk"><picture><source media="(max-width: 500px)" srcset="assets/ipk-small.png"><img src="assets/ipk.png" width="94" alt="Download LG TV IPK"></picture></a></td></tr>
<tr><td><strong>Windows</strong><br>x64 · 3.1.3</td><td align="center"><a href="guides/windows.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Windows installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-windows.exe"><picture><source media="(max-width: 500px)" srcset="assets/exe-small.png"><img src="assets/exe.png" width="94" alt="Download Windows EXE"></picture></a></td></tr>
<tr><td><strong>Android Mobile</strong><br>Touch · 3.1.3</td><td align="center"><a href="guides/android.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Android Mobile installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-android.apk"><picture><source media="(max-width: 500px)" srcset="assets/apk-small.png"><img src="assets/apk.png" width="94" alt="Download Android Mobile APK"></picture></a></td></tr>
<tr><td><strong>Android TV</strong><br>Google TV · 3.1.3</td><td align="center"><a href="guides/android-tv.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Android TV installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-android-tv.apk"><picture><source media="(max-width: 500px)" srcset="assets/apk-small.png"><img src="assets/apk.png" width="94" alt="Download Android TV APK"></picture></a></td></tr>
<tr><td><strong>Fire TV</strong><br>Fire OS · 3.1.3</td><td align="center"><a href="guides/fire-tv.md"><picture><source media="(max-width: 500px)" srcset="assets/guide-small.png"><img src="assets/guide.png" width="94" alt="Fire TV installation guide"></picture></a></td><td align="center"><a href="https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-fire-tv.apk"><picture><source media="(max-width: 500px)" srcset="assets/apk-small.png"><img src="assets/apk.png" width="94" alt="Download Fire TV APK"></picture></a></td></tr>
</tbody>
</table>

[Release notes](CHANGELOG.md) · [Check a download (optional)](VERIFY.md)

<details>
<summary><strong>Which installer do I need?</strong></summary>

- **Samsung** can install from the Apps2Samsung catalog or TV-Store. Use the WGT for manual installation. Either tool signs the app for your TV.
- **LG** needs the IPK and an active Developer Mode session. Extend the session before it expires.
- **Windows x64** only needs the EXE. Open it from Downloads. This build is self-signed. Stop if Windows blocks setup or warns about the publisher. Keep system protections enabled.
- **Android** has three distinct APKs. Use Mobile for touch, Android TV for Google TV and Android TV remotes, and Fire TV for Android-based Fire OS. Vega OS cannot install APKs.

Skip the automatic **Source code** archives in Releases. They contain this repository’s guides and artwork. The six installers are separate attachments.

Windows uses [FFmpeg](https://ffmpeg.org/) under the [LGPL v2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). [FFmpeg source and build files](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/FFmpeg-source-electron-45.8.3.zip) are available separately.

</details>

## First launch

Tmsa7 Player starts with an empty library. You supply your own authorized media. No channels, playlists or subscriptions are included.

1. Choose **[Jellyfin](SETUP.md#connect-jellyfin)**, **Xtream Codes**, **M3U URL** or **Stalker / MAG**. On Windows you can also open a folder of local videos.
2. [Add your source](SETUP.md) directly on your device. Keep your credentials and playlist URL private.
3. Pick **Live TV**, **Movies** or **Series**. Available sections depend on your source.

Select a movie to read its story and choose a source, audio and subtitles. For a quick return, [Continue Watching](SETUP.md#continue-watching) resumes playback in one click. **Watch History** opens details for a movie or episode you watched.

Open **Subtitles** on the movie page to choose a track or search by language before you press Play. You can also use **CC** while watching. When available, results include subtitle providers from your Jellyfin server. If the lines arrive early or late, [sync them during dialogue](SETUP.md#subtitles-and-timing).

![Example film library showing categories, search and favorites](assets/samsung-catalog.jpg)

*Sample library with fictional titles. Each installation guide includes a short video tour.*

## Updates and support

All editions check GitHub automatically. For a manual update, open **Settings → Check for updates**.

- **[Windows](guides/windows.md#updates)** installs verified updates when you close the app on standard installations from 2.18.23. You can turn this off in **Settings**. On older versions, choose **Install update** once.
- **Android and Fire TV** download the installer and wait for you to select **Install update**. On a metered Android or Fire TV connection, select **Download update** first.
- **Samsung** — The [update button](guides/samsung.md#update-an-existing-copy) opens Tmsa7 Player in TV-Store. Select **Update** there. Without TV-Store, scan the QR code when an update is available.
- **LG** shows a QR code for the IPK. Finish the update with [Developer Mode](guides/lg.md#updates).

If you only see **On GitHub**, install the [latest version for your device](#downloads) over your existing copy. Uninstalling can erase your profiles.

## Support Tmsa7

Enjoying movie night? 🍿 [Buy me a coffee on Ko-fi ☕](https://ko-fi.com/tmsa7player) or [leave a tip of any size on PayPal](https://www.paypal.com/paypalme/khaldoun96).

On Android Mobile, tap **Ko-fi** or **PayPal** in Settings. On a TV, scan the code with your phone.

Your coffee helps me test updates on more devices. Every feature stays free. A bug report or a suggestion helps too.

<details>
<summary>Scan a QR code with your phone</summary>

| [Ko-fi](https://ko-fi.com/tmsa7player) | [PayPal](https://www.paypal.com/paypalme/khaldoun96) |
| :---: | :---: |
| <img src="assets/support-kofi.png" alt="Ko-fi QR code for Tmsa7 Player" width="148"> | <img src="assets/support-paypal.png" alt="PayPal QR code for Tmsa7 Player" width="148"> |

</details>

### Help

- [Fix a playback or installation problem](TROUBLESHOOTING.md)
- [Report a bug or suggest a feature](SUPPORT.md)
- [Report a security issue privately](SECURITY.md)

---

**By Tmsa7** · Free to use on all six platforms. The application source stays private.

[Privacy](PRIVACY.md) · [Project](PROJECT.md) · [Usage and licenses](NOTICES.md)
