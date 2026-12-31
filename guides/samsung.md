# Samsung Smart TV

**Tizen 5.0 or later.** Use an Android phone or a computer on the same home network as your TV. Apps2Samsung signs the player for your TV and installs it. You only need the phone or computer for setup and updates.

1. **[Download the Samsung WGT](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-samsung.wgt)** on your phone or computer. Keep the file intact.
2. Get [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases) on that device and open it. Select your TV.
3. If prompted, follow **Fix Developer Mode**. See the steps below if this is your first install.
4. Choose **Install → Install a file** and select the WGT. Follow the Samsung signing prompts, then wait for installation to finish.
5. On your TV, open **Apps → Tmsa7 Player** and [add your first source](../SETUP.md).

### Updates

Install this build once using the steps above. Future versions are detected automatically. When a new file is available, select **Settings → Download update** and scan the QR code with a phone. It opens the public GitHub download for this TV. You can also use the link above on a computer. Use the same Developer Mode installation steps to finish.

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
