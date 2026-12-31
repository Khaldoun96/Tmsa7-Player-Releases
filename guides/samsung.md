# Samsung Smart TV

**Tizen 5.0 or later.** Use [Apps2Samsung](https://apps2samsung.com/) on an Android phone or computer on the same home network as your TV. This is a developer-mode installation. You can turn off the phone or computer once the player is installed.

## Install from GitHub

1. Open Apps2Samsung and select your TV. If prompted, follow **Fix Developer Mode** or use the first-time steps below.
2. Open **Settings → Installing → Your sources**. Add this repository once.

   ```text
   https://github.com/Khaldoun96/Tmsa7-Player-Releases
   ```

3. Find **Tmsa7 Player** in the catalog under your added source. Choose the Samsung WGT if asked. Select **Install**. The first install prompts you to sign in to Samsung to create a certificate for your TV.
4. On your TV, open **Apps → Tmsa7 Player** and [add your first source](../SETUP.md).

**Missing the source option?** [Download the Samsung WGT](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-samsung.wgt), keep it intact and use **Install → Install a file** in Apps2Samsung.

## Update without losing your accounts

Open Apps2Samsung on the same phone or computer, select the TV and refresh your sources. Install the newer version over the existing copy with the same author certificate. Keep **Uninstall installed version first** off.

Tmsa7 Player checks GitHub automatically. Its **Settings → Download update** QR code is an alternative way to get the WGT. The phone or computer still handles signing and installation. Adding a GitHub link in Apps2Samsung does not add the app to TV-Store on your TV.

[How Apps2Samsung sources work](https://github.com/Apps2Samsung/tizen-community-packages) · [Apps2Samsung installation help](https://github.com/Apps2Samsung/Apps2Samsung/wiki)

<details>
<summary><strong>First time? Turn on Developer Mode</strong></summary>

1. Note the IP address of the phone or computer shown in Apps2Samsung.
2. On the TV, open **Home → Apps** and enter **12345** using the remote or the number pad. On Tizen 10, open **App Settings** first.
3. Turn on **Developer Mode**. Enter the phone or computer address in **Host PC IP**. The TV has its own separate address.
4. Confirm and restart the TV. Hold the remote’s power button until the Samsung logo appears. Select the TV again in Apps2Samsung.

[Samsung’s developer instructions](https://developer.samsung.com/smarttv/develop/getting-started/using-sdk/tv-device.html) · [Apps2Samsung help](https://github.com/Apps2Samsung/Apps2Samsung/wiki/FAQ)

</details>

<details>
<summary><strong>Choose a phone or computer</strong></summary>

- **Android** — Install the Apps2Samsung APK on your phone. Restore any temporary installation permission afterward.
- **Windows, macOS or Linux** — Get the matching Apps2Samsung desktop build. Extract it if needed. If your system blocks it, stop and use a supported alternative.
- **iPhone** — The [Apps2Samsung iPhone method](https://github.com/Apps2Samsung/Apps2Samsung#iphone) uses SideStore and needs a computer for initial setup. You can also install from the computer directly.

</details>

<details>
<summary><strong>Updates, certificates and missing TVs</strong></summary>

The WGT is unsigned. Apps2Samsung can use your Samsung account to create the signing certificate. Save its backup privately before switching installer devices. Never post that backup or your account details.

Use the same author certificate when installing a newer WGT. Leave **Uninstall installed version first** off. If the certificate differs, stop and recover the original. Uninstalling can erase your profiles.

If your TV doesn’t appear, avoid guest Wi-Fi, recheck **Host PC IP**, then try **Add TV by IP** with the TV’s address.

</details>

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Interface preview

[![Samsung TV home screen with sample data](../assets/samsung.jpg)](../assets/samsung.mp4)

Open the image for a short, silent tour. The examples use fictional data.
