# Tmsa7 Player for Samsung TV

**Tizen 5.0 or later** · Free · Bring your own playlist or account

**Installing for the first time?** [Start with Apps2Samsung](#first-installation) on your phone or computer. If TV-Store is already set up, search for **Tmsa7 Player** on the TV and select **Install**.

[Update with the remote](#update-an-existing-copy) · [Automatic updates](#automatic-updates) · [Apps2Samsung settings](#keep-your-accounts-when-updating) · [Manual WGT installation](#manual-wgt-installation)

## Update an existing copy

In **Tmsa7 Player 1.7.34 and later**, use the remote to open the player’s [TV-Store](#optional-tv-store-setup) page directly from Settings.

1. Open **Tmsa7 Player → Settings**. From the first account, press **Up** to reach the update button.
2. Select **Check for updates** or **Download update** and press **OK**. If TV-Store opens on its home screen, search for **Tmsa7 Player**.
3. In TV-Store, choose **Update**. The button in the player only opens the store.

**Seeing Installed instead of Update?** Compare your version with the **Samsung TV** row in [Downloads](../README.md#downloads). The community catalog can lag behind GitHub. If GitHub has a newer Samsung version, check the store again later. Keep your existing copy installed.

- **On 1.7.33 or earlier**, open TV-Store directly and search for **Tmsa7 Player** to get the first update.
- **Without TV-Store**, the button checks GitHub and shows a QR code when a newer version is available. Scan it to [install the WGT](#manual-wgt-installation), or skip the file and use **Apps2Samsung → On the TV → Tmsa7 Player → Update**.

Tmsa7 Player checks GitHub about every 12 hours while active. This check never opens the store by itself. To let the TV install updates for you, [enable automatic updates in TV-Store](#automatic-updates).

## First installation

Use [Apps2Samsung](https://apps2samsung.com/) on an Android phone or computer on the same home network as your TV. Tmsa7 Player is in the [community catalog](https://github.com/Apps2Samsung/tizen-community-packages), so you can skip the manual download.

1. **Open Apps2Samsung.** Note the local IP address it shows for your phone or computer.
2. **Enable Developer Mode.** On the TV, open **Home → Apps** and enter **12345** using the remote or on-screen number pad. If needed, open **App Settings** first. Turn Developer Mode on, enter the **phone or computer’s IP** in **Host PC IP**, then confirm. Restart the TV by holding the remote’s power button until the Samsung logo appears.
3. **Connect.** Select your TV in Apps2Samsung. Check the model if several TVs appear. If it is missing, check that both devices are on the same home network and try **Add TV by IP** with the **TV’s IP**.
4. **[Set the three switches below](#keep-your-accounts-when-updating)** in Apps2Samsung before installing.
5. **Find Tmsa7 Player** in the Apps2Samsung catalog and select **Install**. Follow the Samsung sign-in prompt to create a signing certificate for your TV. Apps2Samsung can reuse it while it is valid and covers this TV. If the app is missing, use the [manual WGT option](#manual-wgt-installation).
6. On the TV, open **Apps → Tmsa7 Player**. [Connect your Jellyfin library](../SETUP.md#connect-jellyfin) or [add your IPTV service](../SETUP.md). No channels, media or subscriptions are included.

<details>
<summary>Which device can I use?</summary>

- **Android** — Install [Apps2Samsung](https://apps2samsung.com/) on your phone. Restore any temporary installation permission afterward.
- **Windows, macOS or Linux** — Get the matching Apps2Samsung desktop build. Extract the desktop download if needed. If your system blocks it, stop and use a supported alternative.
- **iPhone** — The [iPhone setup](https://github.com/Apps2Samsung/Apps2Samsung#iphone) uses SideStore and needs a computer for the first setup. You can install directly from that computer instead.

</details>

## Keep your accounts when updating

On your phone or computer, open **Apps2Samsung → Settings → Installing**. These options apply to all apps installed through this copy of Apps2Samsung. For automatic updates on the TV, use [TV-Store settings](#automatic-updates).

| Setting | Choose | Why |
| --- | :---: | --- |
| Always create a new certificate | **Off** | Reuse the saved signing identity. |
| Uninstall installed version first | **Off** | Keep the existing app and its local data in place. |
| Install over installed version | **On** | Try to update in place first. |

Already installed the public WGT? Check **On the TV** for **Update** first. The catalog can recognize your existing copy by its app ID.

> [!IMPORTANT]
> Use the original author certificate. If the TV refuses an in-place update, the installer may try to remove the app. **Cancel any removal prompt** to avoid losing saved profiles. Before switching phones or computers, export a private backup under **Settings → Backup and diagnostics** and import it on the new device. Never post that backup, its password or account details.

## Optional TV-Store setup

[TV-Store](https://github.com/Apps2Samsung/TV-Store#setting-it-up) is a separate community app. Set it up once to install and update apps with the remote. You can also keep using Apps2Samsung alone.

1. With **Host PC IP** still set to your phone or computer, use Apps2Samsung 3.0 or later to install **TV-Store** by **Apps2Samsung** from its catalog. Open it on your TV.
2. **Use only a TV you trust.** In Apps2Samsung, choose your TV and open **TV-Store → Arm TV-Store**. This copies all signing profiles held by Apps2Samsung, including their private keys, to that TV so it can sign installations. Wait for confirmation before changing the address. If you prefer to keep the keys on your phone or computer, skip this setup.
3. Note the original **Host PC IP**. On the TV, reopen Developer Mode, leave it on and change **Host PC IP** to `127.0.0.1`. Restart the TV, then open TV-Store again.
4. Close Apps2Samsung on the phone or computer once setup is complete. Some TVs allow only one installer connection at a time.
5. From the top of the TV-Store list, press **Up** to reach **Settings**. Review **Connect from Apps2Samsung** and **Install from a browser**. Turn off access you don’t use. If you keep the connection enabled, use **Devices that may connect** to select trusted devices. An empty selection allows any device on the local network.

## Automatic updates

After [setting up TV-Store](#optional-tv-store-setup), open it on your TV. At the top of the app list, press **Up** and open **Settings**. Automatic updates are off by default.

1. Turn on **Update apps automatically**. This reveals **Choose the apps**.
2. Open **Choose the apps**. For **Tmsa7 Player only**, select **None**, then switch on **Tmsa7 Player**. Leave **All** selected if you want every compatible app updated, including future installs.
3. Turn on **Update TV-Store automatically** to keep the store itself up to date. If it closes during its own update, wait a minute and reopen it.
4. Leave **Update while TV-Store is closed** off. This experimental option depends on your TV’s firmware.

**For automatic updates to run**, close Apps2Samsung on your phone or computer, return to the TV-Store home screen and leave it open and idle. TV-Store refreshes its catalog about every 10 minutes while open. If an update fails, open **On the TV** and select **Update** next to Tmsa7 Player to see why.

## Manual WGT installation

**[Download the latest Samsung WGT](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-samsung.wgt)** on your phone or computer. Keep **Tmsa7-Player-samsung.wgt** intact, even if your device offers to extract it. The download is unsigned. Choose one installer to sign it for your TV.

**Apps2Samsung** — With your TV connected, choose **Install → Install a file**. Select the WGT and use the same Samsung certificate. Check the version under **On the TV** when it finishes.

**TV-Store** — If you have already armed the store, you can [send the WGT from a browser](https://github.com/Apps2Samsung/TV-Store/blob/main/docs/browser.md).

1. Open TV-Store on the TV. Close Apps2Samsung on your phone and computer so the store can use the TV’s developer connection.
2. On the same trusted home network, scan the file upload QR code in TV-Store **Settings** or open the upload address there. It ends in `/upload`.
3. Choose **Tmsa7-Player-samsung.wgt** and send it. On the TV, confirm the sender, name and version, then select **Install on this TV**. Cancel any request to remove the existing app.

<details>
<summary><strong>TV-Store says SDB_BUSY or NO_UPLOAD</strong></summary>

- **SDB_BUSY** — Another phone or computer is using the TV’s developer connection. Close Apps2Samsung or disconnect that session. Leave TV-Store open.
- **NO_UPLOAD** — The file is no longer waiting. Select **Back to the store**, send the WGT again and use the **new** install prompt.

</details>

<details>
<summary>How do I reconnect my phone or computer?</summary>

Open TV-Store on the TV, enable **Connect from Apps2Samsung** and use Apps2Samsung 3.2 or later on a trusted device. To return to direct installation, restore the original **Host PC IP** in Developer Mode and restart the TV.

</details>

[Samsung Developer Mode](https://developer.samsung.com/smarttv/develop/getting-started/using-sdk/tv-device.html) · [Apps2Samsung settings](https://github.com/Apps2Samsung/Apps2Samsung/wiki/Configuration) · [Certificates and updates](https://github.com/Apps2Samsung/Apps2Samsung/wiki/FAQ) · [TV-Store settings](https://github.com/Apps2Samsung/TV-Store/blob/main/docs/settings.md)

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Watching and subtitles

In **Movies** or **Series**, [Continue Watching](../SETUP.md#continue-watching) resumes immediately. **Watch History** opens details. For card actions, use **⋯ Options** beside Search, then choose a title with **OK**.

Press **OK** to show the player controls and open the subtitle menu. In the catalog, move to a long name to see more of the title.

To download subtitles, search in your language. Try another source if a file is missing or the release name differs from yours. Results can include The Subtitle DB, OpenSubtitles, SubSense and Arabic Hub. Reopen the subtitle menu during dialogue to use [Auto-sync](../SETUP.md#subtitles-and-timing) or adjust the delay manually. If prompted, choose the line you just heard.

## Interface preview

[![Samsung TV home screen with sample data](../assets/samsung.jpg)](../assets/samsung.mp4)

Select the image for a 15-second silent tour recorded with sample data. The video shows an earlier version.
