# Windows

**For 64-bit Windows PCs (x64).** You only need the installer.

1. **[Download Tmsa7 Player for Windows (.exe)](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-windows.exe)** on your PC.
2. Close the player if it’s running. Open **Downloads** and double-click **Tmsa7-Player-windows.exe**. For a first installation, select your own Windows account. For an update, keep the previous installation scope.
3. Open **Tmsa7 Player** from Start if it doesn’t open automatically. [Connect Jellyfin](../SETUP.md#connect-jellyfin), [add an IPTV service or open a local video folder](../SETUP.md).

> This build uses a self-signed certificate. If Windows blocks it or warns about the publisher, stop and wait for a trusted build. Keep SmartScreen and Defender on.

## Updates

**Upgrading from 2.18.22 or earlier?** Open **Settings** and select **Install update** once when the download is ready.

From **2.18.23**, standard installations download and verify each update in the background. Close the app normally when you finish watching to start setup. Windows may ask for administrator approval if you installed for all users.

To choose when to install, turn off **Install updates when I close the app** in **Settings**. You can still select **Install update** there. Portable copies, custom locations and installations where the app cannot determine the correct copy use manual updates.

If you only see **On GitHub**, download the EXE above and run it under the same Windows account. Keep the previous installation scope so the installer updates your existing copy.

<details>
<summary><strong>Check your PC or download</strong></summary>

- In Windows, open **Settings → System → About**. Under **System type**, look for a 64-bit operating system and an x64 processor.
- If Windows asks which app should open the file, check that you downloaded **Tmsa7-Player-windows.exe**. The GitHub source archives contain the guides and artwork.

[Microsoft’s SmartScreen overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)

</details>

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Watching and subtitles

In **Movies** or **Series**, [Continue Watching](../SETUP.md#continue-watching) resumes immediately. **Watch History** opens details. Click **⋯** or right-click the card for options.

Select **CC** in the player. You can also load a local SRT or VTT file. Hover over a cut-off catalog title or move to it with the keyboard to read its full name.

Press **C** or open **CC → Embedded subtitles**. Choose a language to switch tracks, or select **Off**. The player can read text tracks in supported MKV and MP4 videos as well as HLS subtitles. Image-based tracks and some streaming formats may be unavailable.

To download subtitles, search in your language. Try another source if a file is missing or the release name differs from yours. Results can include The Subtitle DB, OpenSubtitles, SubSense and Arabic Hub. Reopen the subtitle menu during dialogue to use [Auto-sync](../SETUP.md#subtitles-and-timing) or adjust the delay manually. If prompted, choose the line you just heard.

## Interface preview

[![Windows home screen with sample data](../assets/windows.jpg)](../assets/windows.mp4)

Select the image for a 15-second silent tour recorded with sample data. The video shows an earlier version.

Windows uses [FFmpeg](https://ffmpeg.org/) under the [LGPL v2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). [FFmpeg source and build files](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/FFmpeg-source-electron-45.8.3.zip) are available separately.
