# Tmsa7 Player for Samsung TV

**Tizen 5.0 or later** · Free · Bring your own playlist or account

**TV-Store already set up?** Open it on the TV, search for **Tmsa7 Player** and select **Install** or **Update**. If it shows **Installed**, compare the version with [Downloads](../README.md#downloads).

**First time?** Start with [Apps2Samsung](https://apps2samsung.com/) on an Android phone or computer connected to the same home network as your TV. Tmsa7 Player is listed in the [Apps2Samsung community catalog](https://github.com/Apps2Samsung/tizen-community-packages). You can install it there without downloading a file yourself.

[Update an existing copy](#update-an-existing-copy) · [Optional TV-Store setup](#optional-tv-store-setup) · [Manual WGT installation](#manual-wgt-installation)

## First installation

1. **Open Apps2Samsung.** Note the local IP address it shows for your phone or computer.
2. **Enable Developer Mode.** On the TV, open **Home → Apps** and enter **12345** using the remote or on-screen number pad. If needed, open **App Settings** first. Turn Developer Mode on, enter the **phone or computer’s IP** in **Host PC IP**, then confirm. Restart the TV by holding the remote’s power button until the Samsung logo appears.
3. **Connect.** Select your TV in Apps2Samsung. Check the model if several TVs appear. If it is missing, check that both devices are on the same home network and try **Add TV by IP** with the **TV’s IP**.
4. **[Set the three switches below](#keep-your-accounts-when-updating)** in Apps2Samsung before installing.
5. **Find Tmsa7 Player** in the Apps2Samsung catalog and select **Install**. Follow the Samsung sign-in prompt to create a signing certificate for your TV. Apps2Samsung can reuse it while it is valid and covers this TV. If the app is missing, use the [manual WGT option](#manual-wgt-installation).
6. On the TV, open **Apps → Tmsa7 Player** and [add your own source](../SETUP.md). The player includes no channels or subscriptions.

<details>
<summary>Which device can I use?</summary>

- **Android** — Install [Apps2Samsung](https://apps2samsung.com/) on your phone. Restore any temporary installation permission afterward.
- **Windows, macOS or Linux** — Get the matching Apps2Samsung desktop build. Extract the desktop download if needed. If your system blocks it, stop and use a supported alternative.
- **iPhone** — The [iPhone setup](https://github.com/Apps2Samsung/Apps2Samsung#iphone) uses SideStore and needs a computer for the first setup. You can install directly from that computer instead.

</details>

## Keep your accounts when updating

In **Apps2Samsung → Settings → Installing**, use these settings. They apply to other apps installed through this copy of Apps2Samsung too.

| Setting | Choose | Why |
| --- | :---: | --- |
| Always create a new certificate | **Off** | Reuse the saved signing identity. |
| Uninstall installed version first | **Off** | Keep the existing app and its local data in place. |
| Install over installed version | **On** | Allow an in-place update. |

> [!IMPORTANT]
> If asked to remove the existing app, **cancel**. Removing it can erase saved profiles. Check that you are using the original author certificate. Before switching phones or computers, export a private backup under **Settings → Backup and diagnostics** and import it on the new device. Never post that backup, its password or account details.

## Update an existing copy

Use the same signing identity as before. If you installed the public WGT manually, check for an update before installing another copy. The catalog can recognize it by its app ID.

- **With TV-Store** — Open the store on your TV, find **Tmsa7 Player** and select **Update**. You can also turn on [automatic updates](#automatic-updates).
- **With Apps2Samsung** — Select your TV, open **On the TV** and choose **Update** next to Tmsa7 Player if offered.
- **Inside Tmsa7 Player 1.7.34 or later** — Press the update button in **Settings** to open the Tmsa7 Player page in TV-Store. If the store opens on its home page, search for **Tmsa7 Player**. If the store is unavailable, the button checks GitHub or shows the QR code for an available update. Scan it on your phone and [install the WGT](#manual-wgt-installation).

On older versions, open TV-Store yourself. For automatic updates, leave TV-Store open and idle with [app updates enabled](#automatic-updates). Tmsa7 Player also checks GitHub about every 12 hours while active. That check never opens the store on its own.

The catalog can take time to refresh. Compare the **Tizen version** in [Downloads](../README.md#downloads) with the installed version. Some releases only update other devices.

## Optional TV-Store setup

[TV-Store](https://github.com/Apps2Samsung/TV-Store#setting-it-up) is a separate community app. Set it up once to install and update apps with the remote. You can also keep using Apps2Samsung alone.

1. With **Host PC IP** still set to your phone or computer, use Apps2Samsung 3.0 or later to install **TV-Store** by **Apps2Samsung** from its catalog. Open it on your TV.
2. **Use only a TV you trust.** In Apps2Samsung, choose your TV and open **TV-Store → Arm TV-Store**. This copies all signing profiles held by Apps2Samsung, including their private keys, to that TV so it can sign installations. Wait for confirmation before changing the address. If you prefer to keep the keys on your phone or computer, skip this setup.
3. Note the original **Host PC IP**. On the TV, reopen Developer Mode, leave it on and change **Host PC IP** to `127.0.0.1`. Restart the TV, then open TV-Store again.
4. Close Apps2Samsung on the phone or computer once setup is complete. Some TVs allow only one installer connection at a time.
5. From the top of the TV-Store list, press **Up** to reach **Settings**. Review **Connect from Apps2Samsung** and **Install from a browser**. Turn off access you don’t use. If you keep the connection enabled, use **Devices that may connect** to select trusted devices. An empty selection allows any device on the local network.

### Automatic updates

- Turn on **Update apps automatically** to install updates while TV-Store is open. **Choose the apps** defaults to **All**. To update just this player, select only **Tmsa7 Player**.
- **Update TV-Store automatically** controls the store’s own updates separately.
- **Update while TV-Store is closed** is experimental and depends on the TV’s firmware. Leave it off for normal use.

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

## Interface preview

[![Samsung TV home screen with sample data](../assets/samsung.jpg)](../assets/samsung.mp4)

Select the image for a 15-second silent tour recorded with sample data. The video shows an earlier version.
