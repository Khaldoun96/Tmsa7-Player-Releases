# Amazon Fire TV

Check **Settings → My Fire TV → About**. Use this installer on **Fire OS 6 or later**. Devices running Vega OS cannot install APKs. The Android TV Downloader code points to a different edition.

## Send from your Android phone

1. Check the Amazon Appstore for **Send files to TV** by Yablio. If it’s available, install it on the TV and [on your phone](https://play.google.com/store/apps/details?id=com.yablio.sendfilestotv). Use the same Wi-Fi.
2. **[Download the Fire TV APK](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-fire-tv.apk)** on your phone. Choose **Receive** on the TV and **Send** on the phone. Select the APK and the Fire TV.
3. Open the received file on Fire TV and choose **Install → Open**. [Connect your Jellyfin library](../SETUP.md#connect-jellyfin) or [add your IPTV service](../SETUP.md).

If asked, allow installation for the receiving app only for this step. Restore the permission afterward.

<details>
<summary><strong>Use Downloader directly on Fire TV</strong></summary>

If your model supports [Downloader by AFTVnews](https://www.aftvnews.com/downloader/), install it from the Amazon Appstore. In Downloader, enter the address below and choose **Go**. Check that the download is **Tmsa7-Player-fire-tv.apk**, then select **Install → Open** and [add your first source](../SETUP.md). Restore any temporary installation permission afterward.

```text
https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-fire-tv.apk
```

</details>

<details>
<summary><strong>Where are the install permission and the player?</strong></summary>

- Look under **Settings → My Fire TV → Developer Options → Install unknown apps**. Some TVs use **Device & Software** or **Apps from Unknown Sources**. If Developer Options is hidden, open **About**, highlight the device name, press **Select** seven times and go back.
- Keep device protections enabled and stop if installation is blocked by policy or a security alert. ADB debugging is unnecessary for these methods.
- Open **Settings → Applications → Manage Installed Applications → Tmsa7 Player → Launch application** if you cannot see a shortcut.

[Amazon device guide](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices) · [Amazon’s computer installation method](https://developer.amazon.com/docs/fire-tv/installing-and-running-your-app)

</details>

## Updates

Open **Settings → Check for updates** in Tmsa7 Player. The APK downloads automatically on an unmetered connection. On a metered connection, choose **Download update** first.

1. Select **Install update**. If the device asks for installation permission, allow it for Tmsa7 Player, return to the player and select **Install update** again.
2. Choose **Update** in the system installer. Restore any temporary permissions afterward.

If you only see **On GitHub**, open the latest **Fire TV APK** from the link above and choose **Update**. Keep your existing copy if the device reports a [signature mismatch](https://developer.android.com/google/play/app-updates) or asks you to uninstall. Removing the app can erase profiles.

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Watching and subtitles

In **Movies** or **Series**, [Continue Watching](../SETUP.md#continue-watching) resumes immediately. **Watch History** opens details. For card actions, use **⋯ Options** beside Search, then choose a title with **OK**.

During an episode, press **Down** to highlight an episode button. Use **Left** or **Right** to select Previous or Next, then press **OK**. **Back** leaves the selection. Outside this selection, **Left** and **Right** still seek.

Press **Up** or **Menu** during a movie or episode to open subtitles. Pause on a long catalog title to give it more room.

To download subtitles, search in your language. Try another source if a file is missing or the release name differs from yours. Results can include The Subtitle DB, OpenSubtitles, SubSense and Arabic Hub. Reopen the subtitle menu during dialogue to use [Auto-sync](../SETUP.md#subtitles-and-timing) or adjust the delay manually. If prompted, choose the line you just heard.

## Interface preview

[![Fire TV home screen with sample data](../assets/fire-tv.jpg)](../assets/fire-tv.mp4)

Select the image for a 15-second silent tour recorded with sample data. The video shows an earlier version.
