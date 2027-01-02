# Privacy and your data

Tmsa7 Player is free. You can use it without a central Tmsa7 account, device registration or license check. The player starts empty. You choose which authorized sources to add.

## What stays on your device

The player saves profiles, preferences, favorites and viewing progress in local app storage. Profiles can contain provider credentials or playlist links with embedded access tokens. The Windows player can also index local media you select.

Continue Watching and Watch History can store a limited list of titles, movie and episode identifiers, playback positions, times, completion status, artwork references and track choices locally for each profile. Removing a card affects only the selected list on this device. It does not erase playback history on Jellyfin. On Samsung, a session-only profile loses progress when you close the app. A saved profile can retain a small list of identifiers and positions even when its full catalog is cleared. Auto-sync works locally with subtitle timings and, when needed, your choice of a line. It does not upload audio or record your microphone.

Anyone with access to your device may be able to use saved profiles. Remove them in **Settings** before handing the device to someone else. Removing a local profile leaves your separate provider account in place. There is no Tmsa7 cloud backup to restore a lost profile.

## When the player connects to other services

- **Jellyfin** receives your sign-in details or Quick Connect exchange, library searches, media requests, favorites and playback progress. The player saves the server address, account identifiers, a generated client ID and a session token after sign-in. Treat links and logs containing a token as private. Removing the profile does not erase history on the server.
- **Combined libraries** can send an IPTV title to your linked Jellyfin server to look for a matching copy. Choose **Separate** in playback settings to keep searches independent. If you request subtitles, the server may contact its own subtitle providers for a matching movie or episode.
- **Your provider** receives requests for sign-in, listings, guides and playback. A Stalker portal may receive the MAC address you enter. Providers and the servers they link to for media or artwork can see your IP address and the requested resources.
- **Connection security** depends on the source. Prefer [HTTPS](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/TLS) when your provider offers it. Plain HTTP can expose credentials, links and viewing requests in transit.
- **Embedded subtitles** are part of your video. Selecting one does not send the video to a subtitle search service.
- **Online subtitles** on all six platforms can send a title or media ID, language, season and episode to external services. On the movie page, an online subtitle search starts when you request it and choose a language. Searches can contact several services at once. Cinemeta can resolve the title. All editions can query The Subtitle DB, OpenSubtitles through Stremio, the Arabic subtitle add-on at `arabic-subtitle-stremio.lovable.app` and SubSense at `subsense.nepiraw.com`. SubSense can query other catalogues with the media ID and language. LG, Windows and the Android editions can also use subtitles.website. Depending on the platform and file, a request can include the filename, file size or video hash. A filename can contain personal details. Restoring a saved subtitle selection can reconnect to those services.
- **Update checks** read a shared `versions.json` file from `raw.githubusercontent.com` shortly after launch and about every 12 hours while the app is visible. A failed check can retry after 15 minutes. You can also check in Settings. The player compares versions locally. The check sends no provider details, device ID, viewing history or installed app version.
- **Update downloads** on Windows, Android and Fire TV contact GitHub and its release asset servers when a newer build is available. The file request identifies the platform and release. A verified installer is cached locally for you to open. On Android and Fire TV the app asks before starting a metered download. On Samsung and LG, scanning a download QR code opens the public file link on your phone. The QR code contains no account or TV identifier.

## GitHub downloads and updates

GitHub hosts the installer files, documentation, example images and videos, checksums and update information. When you visit the repository, download an installer or check for updates, GitHub can receive your IP address, request time and device or browser information. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

The player does not require a GitHub account. If you follow a link to a third-party installer or guide, that service handles your visit under its own terms.

## Project support

The GitHub editions can show a brief invitation to support the project after watching. Local counters and dates limit reminders to four in a rolling year, at least 90 days apart. Opening a support link from inside the player pauses reminders on that device for one year. Scanning a code with another device does not change the reminder schedule. If you disabled reminders in an earlier version, that preference stays in effect while the app retains its local data.

Support links are stored in the app. In Settings, Android Mobile shows two buttons and TV editions show QR codes. Opening a link or following a code takes you to [Ko-fi](https://ko-fi.com/tmsa7player) or [PayPal](https://www.paypal.com/paypalme/khaldoun96). These services handle the visit and any payment under their own privacy policies. Tmsa7 Player does not receive payment details or track whether you donated. All features are free.

Tmsa7 maintains this project on GitHub. If you open an issue, GitHub publishes your account name, message and attachments. We use these reports to answer questions, reproduce problems and improve the player. Reports can remain visible after an issue closes. Other people can copy public content.

For general questions, see [Support](SUPPORT.md). Keep personal details, credentials, playlists, screenshots and logs out of public reports. For a security problem, use [private reporting](SECURITY.md).

## Privacy choices

Remove saved profiles on the device in Settings. You can edit your own issue text on GitHub. If you shared a secret, follow the [security steps](SECURITY.md) immediately. For requests about data held by GitHub, see [GitHub Privacy Support](https://support.github.com/contact/privacy). For data collected by a streaming provider or subtitle service, contact that service directly.

Depending on applicable law you may have rights to access, correct, erase, restrict or obtain a copy of your information, object to processing or complain to a data protection authority.

[Project information](PROJECT.md) · [Back to downloads](README.md#downloads)
