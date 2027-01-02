# Android phones and tablets

**Android 6 or later.** This edition supports touch controls and both screen orientations. For a TV remote, use [Android TV](android-tv.md).

1. On your phone or tablet, **[download the Android Mobile APK](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-android.apk)**.
2. Tap the completed download, or open **Files → Downloads** and tap the APK.
3. Choose **Install → Open**, then [connect your Jellyfin library](../SETUP.md#connect-jellyfin) or [add your IPTV service](../SETUP.md).

<details>
<summary><strong>Android asks for permission to install</strong></summary>

On Android 8 or later, choose **Settings** in the prompt. Allow installation only for the browser or file manager that opened the APK. Return to the download and tap **Install**. Restore the previous permission afterward.

On Android 6 or 7, the temporary setting is **Security → Unknown sources**. Restore the original permission after the attempt, even if it fails. Keep Play Protect on. Stop if your device reports a harmful file or blocks installation by policy.

[Google’s installation permission guide](https://support.google.com/pixelphone/answer/7391672?hl=en)

</details>

<details>
<summary><strong>I downloaded the APK on a computer</strong></summary>

Connect the unlocked phone by USB. Choose **File transfer** on the phone and copy the APK to its **Download** folder. Disconnect the phone and continue from step 2.

[USB transfer instructions](https://support.google.com/android/answer/9064445?hl=en)

</details>

## Updates

Open **Settings → Check for updates** in Tmsa7 Player. The APK downloads automatically on an unmetered connection. On a metered connection, choose **Download update** first.

1. Select **Install update**. If the device asks for installation permission, allow it for Tmsa7 Player, return to the player and select **Install update** again.
2. Choose **Update** in the system installer. Restore any temporary permissions afterward.

If you only see **On GitHub**, open the latest **Android Mobile APK** from the link above and choose **Update**. Keep your existing copy if the device reports a [signature mismatch](https://developer.android.com/google/play/app-updates) or asks you to uninstall. Removing the app can erase profiles.

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Player controls

Tap the picture to show the controls. **Smart** follows your phone while you browse and opens channels, movies and episodes in landscape. Tap **Rotate** to turn the picture for this viewing session. For a permanent choice, open **Settings → Playback & libraries → Screen orientation**. Tap to cycle through **Smart**, **Follow device**, **Always landscape** and **Always portrait**, then choose **Save**.

| To do this | Use this control |
|---|---|
| Prevent accidental touches | Tap the open padlock at the top left. It fills when touch is locked. The title and back arrow stay at the top right in every language. To unlock, tap the video once to reveal the lock, then tap the lock. System gestures and hardware volume keys still work. |
| Watch over another app | Tap picture-in-picture on supported Android 8+ devices. Expand the window to return. If Android blocks it, allow picture-in-picture for Tmsa7 Player in system settings. |
| Listen with the screen off | Choose **⋯ → Play in background**, then press Home or turn off the screen. Use the Android media controls to pause, resume or stop. Leaving playback turns the option off. |
| Pause after a delay | Choose **⋯ → Sleep timer** and select a duration. Choose **Off** to cancel. |
| Fit, crop or stretch | Choose **⋯ → Video size**. Fit preserves the entire image. |
| Adjust brightness or volume | Swipe up or down on the left for screen brightness or on the right for media volume. |
| Change episodes | Tap Previous or Next beside Play. A button appears only when there is an episode in that direction, including across seasons. |
| Skip ten seconds in a movie or episode | Double-tap the left or right side. Double-tap the middle to play or pause. |

## Watching and subtitles

In **Movies** or **Series**, [Continue Watching](../SETUP.md#continue-watching) resumes immediately. **Watch History** opens details. Tap **⋯** on the card for options.

Tap the player to show its controls, then tap **CC**. Press and hold a cut-off catalog title to read its full name without starting playback.

To download subtitles, search in your language. Try another source if a file is missing or the release name differs from yours. Results can include The Subtitle DB, OpenSubtitles, SubSense and Arabic Hub. Reopen the subtitle menu during dialogue to use [Auto-sync](../SETUP.md#subtitles-and-timing) or adjust the delay manually. If prompted, choose the line you just heard.

## Interface preview

[![Android Mobile home screen with sample data](../assets/android.jpg)](../assets/android.mp4)

Select the image for a 15-second silent tour recorded with sample data. The video shows an earlier version.
