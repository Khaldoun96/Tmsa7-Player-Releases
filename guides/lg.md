# LG Smart TV

**webOS with LG Developer Mode** · Use a computer or an Android phone on the same home network as your TV.

> **Using an iPhone or iPad?** Aphanes currently supports Android and Windows only. Follow the [Windows PC steps](#install-from-one-device) to install and update Tmsa7 Player on your TV. No Android phone is required.

## Set up the TV

1. **[Download the LG IPK](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-lg.ipk)** on your computer or Android phone.
2. On the TV, install **Developer Mode** from LG’s app store. Sign in with a free [LG developer account](https://webostv.developer.lge.com/).
3. Turn on **Dev Mode Status**. After the TV restarts, reopen Developer Mode and switch on **Key Server**. Leave this screen open for pairing. Keep the passphrase private.

## Install from one device

- **Windows PC** — Download **Aphanes Desktop** from [Aphanes releases](https://github.com/symonxdd/aphanes/releases). Open it and pair the TV using the IP address and passphrase shown in Developer Mode. Choose the local IPK option and select **Tmsa7-Player-lg.ipk**.
- **Windows, macOS or Linux** — Open [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop/releases). Add the TV in **Developer Mode** using its IP address and passphrase. Choose **Apps → Install** and select **Tmsa7-Player-lg.ipk**.
- **Android phone** — Download the **Android APK** from [Aphanes releases](https://github.com/symonxdd/aphanes/releases) and open the app. Add the TV using its IP address and case-sensitive passphrase. Choose the option to install a local IPK and select **Tmsa7-Player-lg.ipk**. Restore any temporary installation permission on the phone.

After installation, open **Tmsa7 Player** on the TV. [Connect your Jellyfin library](../SETUP.md#connect-jellyfin) or [add your IPTV service](../SETUP.md). You can disconnect the phone or computer.

> **Keep the app installed.** Leave Developer Mode on. Check **Remain Session** and select **EXTEND** while online, before the timer runs out. LG can remove the app and saved profiles when the session ends.

## Updates

The player checks GitHub automatically. When an update is available, choose **Settings → Download update** and scan the QR code with a phone, or use the IPK link above on a computer. [Install the new IPK](#install-from-one-device) over your existing copy. Updating the player does not renew Developer Mode.

- **Pairing failed?** Reopen Developer Mode, switch **Key Server** on again and check the TV’s current IP address.
- **Session expired?** Re-enable Developer Mode and reinstall the player if it disappeared.

[LG pairing and renewal instructions](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app)

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Watching and subtitles

In **Movies** or **Series**, [Continue Watching](../SETUP.md#continue-watching) resumes immediately. **Watch History** opens details. For card actions, use **⋯ Options** beside Search, then choose a title with **OK**.

Show the player controls and open the subtitle menu using the remote or pointer. In the catalog, move to a long name to see more of the title.

To download subtitles, search in your language. Try another source if a file is missing or the release name differs from yours. Results can include The Subtitle DB, OpenSubtitles, SubSense and Arabic Hub. Reopen the subtitle menu during dialogue to use [Auto-sync](../SETUP.md#subtitles-and-timing) or adjust the delay manually. If prompted, choose the line you just heard.

## Interface preview

[![LG TV home screen with sample data](../assets/lg.jpg)](../assets/lg.mp4)

Select the image for a 15-second silent tour recorded with sample data. The video shows an earlier version.
