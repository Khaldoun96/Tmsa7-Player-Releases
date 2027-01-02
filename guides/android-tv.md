# Android TV and Google TV

**Android TV 6 or later** · For TVs and streaming boxes with a remote. [Fire TV](fire-tv.md) and [Android phones and tablets](android.md) use different installers.

## Install with your remote

1. On the TV, open Google Play and install [Downloader by AFTVnews](https://play.google.com/store/apps/details?id=com.esaba.downloader).
2. Open **Downloader → Home**. Enter **3431916** in the address field and select **Go**.
3. Wait for the GitHub download. The file is **Tmsa7-Player-android-tv.apk**. Cancel if you see a different app or a request for account details.
4. Choose **Install** or, if you already have the player, **Update**. Then choose **Open**.

The code downloads the latest TV edition. When the player opens, [connect your Jellyfin library](../SETUP.md#connect-jellyfin) or [add your IPTV service](../SETUP.md). No activation code is needed.

<details>
<summary><strong>Android asks for permission to install</strong></summary>

Choose **Settings** when prompted. On Android 8 and later, allow only the app opening the APK, such as Downloader. You can usually find it under **Settings → Apps → Special app access → Install unknown apps**. Older TVs may use **Security & restrictions → Unknown sources**.

Return to the file and select **Install**. Restore the original permission afterward, even if installation fails. Keep Play Protect on. Stop if your TV reports a harmful file or blocks installation by policy.

[Android installation permissions](https://developer.android.com/distribute/marketing-tools/alternative-distribution)

</details>

## If Downloader is unavailable

**[Download the Android TV APK](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-android-tv.apk)** on a phone or computer. Transfer it using either method below, then open the file **on the TV**.

- **Android phone** — Install [Send files to TV by Yablio](https://play.google.com/store/apps/details?id=com.yablio.sendfilestotv) on both devices. Use the same Wi-Fi. Select **Receive** on the TV, then **Send** on the phone. Choose the APK and your TV. If the TV is missing, check that neither device is on a guest network.
- **Computer and USB drive** — Copy the APK to the drive, eject it and plug it into the TV. Cancel any request to format the drive. Open the APK with a TV file manager.

Look in **Downloads** or on the USB drive if the file did not open. Choose **Install → Open** and [add your own source](../SETUP.md).

## Updates

Open **Settings → Check for updates** in Tmsa7 Player. The APK downloads automatically on an unmetered connection. On a metered connection, choose **Download update** first.

1. Select **Install update**. If the device asks for installation permission, allow it for Tmsa7 Player, return to the player and select **Install update** again.
2. Choose **Update** in the system installer. Restore any temporary permissions afterward.

If you only see **On GitHub**, use the [Downloader code](#install-with-your-remote) again or open the latest Android TV APK and choose **Update**. Keep your existing copy if the device reports a [signature mismatch](https://developer.android.com/google/play/app-updates) or asks you to uninstall. Removing the app can erase profiles.

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Watching and subtitles

In **Movies** or **Series**, [Continue Watching](../SETUP.md#continue-watching) resumes immediately. **Watch History** opens details. For card actions, use **⋯ Options** beside Search, then choose a title with **OK**.

 Open the player’s **Subtitles / CC** menu. On compatible remotes you can also press **Menu**. Pause on a long catalog title to give it more room.

To download subtitles, search in your language. Try another source if a file is missing or the release name differs from yours. Results can include The Subtitle DB, OpenSubtitles, SubSense and Arabic Hub. Reopen the subtitle menu during dialogue to use [Auto-sync](../SETUP.md#subtitles-and-timing) or adjust the delay manually. If prompted, choose the line you just heard.

## Interface preview

[![Android TV home screen with sample data](../assets/android-tv.jpg)](../assets/android-tv.mp4)

Select the image for a 15-second silent tour recorded with sample data. The video shows an earlier version.
