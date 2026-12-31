# LG Smart TV

**webOS with LG Developer Mode.** Connect the TV and your computer or Android phone to the same home network.

1. **[Download the LG IPK](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/Tmsa7-Player-lg.ipk)** on your computer or Android phone.
2. On the TV, install **Developer Mode** from LG’s app store. Sign in with a free [LG developer account](https://webostv.developer.lge.com/).
3. Turn on **Dev Mode Status**. After the TV restarts, reopen Developer Mode and switch on **Key Server**. Leave the screen open.
4. On your computer, open [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop/releases). Add the TV in **Developer Mode** using its IP address and passphrase. For Android, use the phone steps below instead.
5. Select **Apps → Install** and choose the IPK. Start **Tmsa7 Player** on the TV and [add your first source](../SETUP.md).

> **Keep the app installed.** In Developer Mode, check **Remain Session** and select **EXTEND** while online, before the session expires. LG can remove installed apps when Developer Mode ends.

### Updates

Install this build once using the steps above. Future versions are detected automatically. When a new file is available, select **Settings → Download update** and scan the QR code with a phone. It opens the public GitHub download for this TV. You can also use the link above on a computer. Use the same Developer Mode installation steps to finish.

<details>
<summary><strong>Install from an Android phone instead of a computer</strong></summary>

After step 3, open [Aphanes webOS Dev Mode Manager](https://github.com/symonxdd/aphanes/releases) on your phone. Add the TV using its IP address and case-sensitive passphrase. Choose the option to install a local IPK, select your download and wait for confirmation. Restore any temporary phone installation permission. Launch Tmsa7 Player on the TV.

</details>

<details>
<summary><strong>Pairing, session renewal and updates</strong></summary>

- Keep your passphrase private. If pairing fails, reopen Developer Mode, switch **Key Server** on again and check the TV’s current IP address.
- You can disconnect the phone or computer after installation. Keep Developer Mode on and set a reminder to extend the session.
- To update, install the new IPK over the existing app. An update does not renew Developer Mode. If the session has expired, re-enable Developer Mode and reinstall if necessary. Saved profiles may be lost.

[LG pairing and renewal instructions](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app)

</details>

[All devices](../README.md#downloads) · [Get help](../SUPPORT.md)

## Interface preview

[![LG TV home screen with sample data](../assets/lg.jpg)](../assets/lg.mp4)

Open the image for a short, silent tour. The examples use fictional data.
