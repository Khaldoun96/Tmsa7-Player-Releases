# Tmsa7 Player for Samsung TV

**Tizen 5.0 or later** · Free · Bring your own playlist or account

[Download the Samsung WGT](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-samsung.wgt) · [Get Apps2Samsung](https://apps2samsung.com/) · [Update an existing copy](#update-an-existing-copy) · [Optional TV-Store setup](#optional-tv-store-setup)

Use an Android phone or computer on the same home network as your TV. The phone or computer can be turned off after installation. Download only **Tmsa7-Player-samsung.wgt** for your TV. Leave it intact, even if your device offers to extract it.

## First installation

1. **Open Apps2Samsung.** Note the local IP address it shows for your phone or computer.
2. **Enable Developer Mode.** On the TV, open **Home → Apps** and enter **12345** using the remote or on-screen number pad. If needed, open **App Settings** first. Turn Developer Mode on, enter the **phone or computer’s IP** in **Host PC IP**, then confirm. Restart the TV by holding the remote’s power button until the Samsung logo appears.
3. **Connect.** Select your TV in Apps2Samsung. Check the model if several TVs appear. If it is missing, check that both devices are on the same home network and try **Add TV by IP** with the **TV’s IP**.
4. **[Set the three switches below](#keep-your-accounts-when-updating)** in Apps2Samsung before installing.
5. **Choose Install → Install a file** and select the WGT you downloaded. The file starts unsigned. Choose Samsung signing and follow the sign-in prompt the first time. Apps2Samsung signs the package for your TV. You can reuse the saved certificate while it is valid and covers this TV.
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

**Using Apps2Samsung** — Select your TV and check **On the TV**. If the catalog offers **Update** next to Tmsa7 Player, use it. Otherwise download the [latest Samsung WGT](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-samsung.wgt) and use **Install → Install a file** again with the same certificate. Check the installed version under **On the TV**.

<details>
<summary>Save the direct download link in Apps2Samsung</summary>

Under **Settings → Installing → Your sources → Add a source**, paste the following address once. Name it **Tmsa7 Player**. Use this direct link because the repository’s release list can show an older file first. If the old version still appears, reopen Apps2Samsung.

```text
https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-samsung.wgt
```

</details>

**Inside Tmsa7 Player** — The TV app checks GitHub about every 12 hours while active. You can check manually in **Settings**. When an update is available, **Download update** displays a QR code for the file. Apps2Samsung handles signing and installation.

## Optional TV-Store setup

[TV-Store](https://github.com/Apps2Samsung/TV-Store#setting-it-up) is a separate community app for browsing and updating compatible apps with the TV remote. You can keep using Apps2Samsung alone.

> [!NOTE]
> [Tmsa7 Player’s catalog submission](https://github.com/Apps2Samsung/tizen-community-packages/pull/559) is under review. Until the app appears in TV-Store, use the WGT steps above. Saving a download link in Apps2Samsung does not publish it in TV-Store.

1. With **Host PC IP** still set to your phone or computer, use Apps2Samsung 3.0 or later to install **TV-Store** by **Apps2Samsung** from its catalog. Open it on your TV.
2. **Use only a TV you trust.** In Apps2Samsung, choose your TV and open **TV-Store → Arm TV-Store**. This copies all signing profiles held by Apps2Samsung, including their private keys, to that TV so it can sign installations. Wait for confirmation before changing the address. If you prefer to keep the keys on your phone or computer, skip this setup.
3. Note the original **Host PC IP**. On the TV, reopen Developer Mode, leave it on and change **Host PC IP** to `127.0.0.1`. Restart the TV, then open TV-Store again.
4. Close Apps2Samsung on the phone or computer once setup is complete. Some TVs allow only one installer connection at a time.
5. From the top of the TV-Store list, press **Up** to reach **Settings**. Review **Connect from Apps2Samsung** and **Install from a browser**. Turn off access you don’t use. If you keep the connection enabled, use **Devices that may connect** to select trusted devices. An empty selection allows any device on the local network.

### Automatic updates

- **Update apps automatically** checks compatible catalog apps while TV-Store is open. It starts with **All**, including other compatible apps on your TV. To limit updates, open **Choose the apps** and select only the apps you want. If you want only Tmsa7 Player, wait until it appears in the catalog.
- **Update TV-Store automatically** controls the store’s own updates separately.
- **Update while TV-Store is closed** is experimental and depends on the TV’s firmware. Leave it off for normal use.

Once Tmsa7 Player is in the catalog, a manually installed public WGT can be recognized by its app ID. Use the same signing identity. If the version on the TV is already current, there is no update to install.

<details>
<summary>How do I reconnect my phone or computer?</summary>

Open TV-Store on the TV, enable **Connect from Apps2Samsung** and use Apps2Samsung 3.2 or later on a trusted device. If TV-Store reports `SDB_BUSY`, close Apps2Samsung on other devices and retry on the TV. To return to direct installation, restore the original **Host PC IP** in Developer Mode and restart the TV.

</details>

[Samsung Developer Mode](https://developer.samsung.com/smarttv/develop/getting-started/using-sdk/tv-device.html) · [Apps2Samsung settings](https://github.com/Apps2Samsung/Apps2Samsung/wiki/Configuration) · [Certificates and updates](https://github.com/Apps2Samsung/Apps2Samsung/wiki/FAQ) · [TV-Store settings](https://github.com/Apps2Samsung/TV-Store/blob/main/docs/settings.md)

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Interface preview

[![Samsung TV home screen with sample data](../assets/samsung.jpg)](../assets/samsung.mp4)

Open the image for a short, silent tour. The examples use fictional data.
