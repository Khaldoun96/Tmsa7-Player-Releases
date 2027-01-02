# Troubleshooting

[Installation](#what-if-installation-fails-or-the-app-disappears) · [Updates](#how-do-i-check-for-an-update) · [Sign-in](#why-does-sign-in-fail) · [Playback](#why-does-playback-stall-or-show-a-black-screen) · [Windows Live TV](#why-does-live-tv-stay-black-or-keep-reconnecting-on-windows) · [Subtitles](#why-are-subtitles-missing)

## How do I check for an update?

1. Open **Settings → Check for updates**. On Samsung 1.7.34 or later this opens TV-Store if available. If the store still shows your current version, allow time for its catalog to refresh. Other editions check GitHub directly.
2. If you only see **On GitHub**, use [Downloads](README.md#downloads) once. LG and Samsung without TV-Store show a QR code for available updates. On metered Android networks choose **Download update** if you want to use data.
3. Follow the update steps for [Samsung](guides/samsung.md), [LG](guides/lg.md), [Android TV](guides/android-tv.md), [Android mobile](guides/android.md), [Fire TV](guides/fire-tv.md) or [Windows](guides/windows.md). Install over the existing copy when possible.

If a download fails, check your free space and connection. Select **Retry update** to start again. A failed check does not deactivate the player. If your device cannot open the installer, use [Downloads](README.md#downloads) and your platform guide. Stop if your device warns that the file is unsafe or the signing identity has changed.

## Why is my library empty?

The player includes no channels, media or subscriptions. Add your authorized source from the sign-in screen or choose **Settings → Add another account**. For a home or shared media server, [connect Jellyfin](SETUP.md#connect-jellyfin). For IPTV, use **Xtream** for a server address plus username and password, **M3U** for a playlist URL, or **Stalker / MAG** for portal details supplied by your provider.

## Why does sign-in fail?

Check the source type, protocol, port, path and accidental spaces. Use HTTPS when available. Verify the device date, time and internet connection. If access has expired or the provider requires a particular portal identifier, contact the provider privately. No Tmsa7 activation code or payment is needed.

## Why does playback stall or show a black screen?

Try a second item from the same source. If only one fails, the stream or its format may be the cause. If several fail, close other streams, reconnect to your network and restart the player. Check your provider’s simultaneous connection limit. If playback consistently fails after seeking, record the approximate position and button sequence for a report.

## Why does Live TV stay black or keep reconnecting on Windows?

Start with **Settings → Check for updates**. If you only see **On GitHub**, run the [Windows installer](guides/windows.md) once. Early builds could detect an update without downloading it.

Live TV chooses a format automatically and remembers what worked for each account. Close other streams on the same account and retry. If playback still fails, hover over the error beside the channel name. Note the short code and the step where playback stopped.

- **HTTP 401 or 403** means the server or an intermediary declined the request. Confirm live access with your provider privately.
- **HTTP 459 COUNTRY** indicates an explicit location restriction returned by the service. Playback settings cannot change access permissions. Ask the provider whether the stream is available for your connection.
- **HTTP 459** has no [standard meaning](https://www.iana.org/assignments/http-status-codes). Live TV tries compatible routes at startup. If all fail, check live access and the supported output format with your provider. Avoid repeated reconnects.
- **HTTP 404** means a requested resource was unavailable. The playback step distinguishes a channel request from a missing playlist or segment.
- **HTTP 429** means the server is limiting requests. Wait before trying again.
- **DNS, NETWORK, PROXY or TIMEOUT** indicates a connection problem. Check whether other channels or networks behave differently.
- **TLS or ACCESS_DENIED** indicates a secure connection or access problem. Keep certificate checks and Windows security protections enabled.
- **HTTPS-CREDENTIALS** means a redirect could expose your sign-in details. **HOST** indicates a different server, **PORT** a different service port and **ENCODING** a link the player could not safely interpret. Ask your provider for a standalone HTTPS playback link.
- **HTTPS-DESTINATION** indicates a restricted address. **HTTPS-LOOP**, **HTTPS-CHAIN** and **HTTPS-POLICY** indicate a loop, restricted redirect chain or disallowed request type.
- **HTTPS** means a secure request led to an HTTP destination the player could not follow safely. Keep your original account URL and ask your provider for an HTTPS feed if the error continues.
- **FORMAT or DECODE** indicates that the player could not read or decode the media. Check whether your provider offers an alternative format.

<details>
<summary>What does the player try automatically?</summary>

All six editions can try other paths on the original provider for eligible Xtream channels. Windows, Android and Fire TV can use eligible provider-issued playback tickets. Samsung and LG can use independent HTTPS tickets from the channel list and may show a general playback error when the TV hides a redirect. Signed M3U links keep their original parameters.

</details>

For support, include the app version, the short code and whether other channels work. Keep stream URLs, credentials and provider details private.

## Why is my Jellyfin library missing?

Check the server address, including the port and any path, on the same device. Ask the owner for a reachable HTTPS address and confirm your Jellyfin account can see the library. Quick Connect must be enabled on the server. Select a partner in playback settings to combine accounts. Live TV uses IPTV.

## Why are subtitles missing?

A Jellyfin server can expose existing text tracks even when it does not allow your account to search its subtitle providers. The player’s other subtitle sources remain available. On IPTV, the Jellyfin search also requires a linked account and a reliable match for the movie.

Play a movie or episode and open **Subtitles / CC**. If the video lacks an embedded track, search online and choose the correct language, title, season and episode. An external service may be unavailable or have no match. See [Privacy](PRIVACY.md) before searching.

**Is the timing off?** First download and select a subtitle. Reopen the menu and choose [Auto-sync](SETUP.md#subtitles-and-timing) during dialogue. If asked, choose the line you just heard. A manual delay can fix a constant offset. If the problem returns after a scene change, look for subtitles matching your cut of the video.

## What if installation fails or the app disappears?

- [Samsung](guides/samsung.md) — For direct installation, set **Host PC IP** to the installer device’s address. For [TV-Store](guides/samsung.md#optional-tv-store-setup), arm it first, then switch to `127.0.0.1` and restart the TV. For **SDB_BUSY** or **NO_UPLOAD**, follow the [TV-Store transfer steps](guides/samsung.md#manual-wgt-installation). If an update asks to remove the app, cancel and [check your certificate and settings](guides/samsung.md#keep-your-accounts-when-updating).
- [LG](guides/lg.md) — Check the Developer Mode timer. Press **EXTEND** while time remains. If the session has expired and the app disappeared, re-enable Developer Mode and reinstall.
- [Android TV and Google TV](guides/android-tv.md#install-with-your-remote) — Enter the code in **Downloader → Home**. If the download stalls or Downloader is unavailable, [transfer the TV APK by phone or USB](guides/android-tv.md#if-downloader-is-unavailable).
- [Android phones](guides/android.md) and [Fire TV](guides/fire-tv.md) — Check the APK edition. Fire TV models running Vega OS cannot use APKs. If a debug build is already installed, its signature may conflict with the release build.
- [Windows](guides/windows.md) — Choose the x64 EXE on a compatible PC. This build uses a self-signed test certificate. If Windows blocks it or warns about the publisher, stop. Keep Windows security protections enabled.

## What if a checksum is wrong?

Do not open or install the file. Check the filename and version against the checksum list from the same release. Download the original file again. If it still differs, keep the file closed and follow the [private reporting steps](SECURITY.md).

## How do I protect my profiles?

Keep your original provider details somewhere private. Profiles are stored locally. Stop if an update asks you to uninstall, erase data or replace a conflicting signature. If data has already been cleared, add the source again using your provider’s details.

Still stuck? Follow the [support steps](SUPPORT.md) without sharing credentials, playlist URLs or device identifiers.
