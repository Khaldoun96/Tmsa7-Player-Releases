# Troubleshooting

## How do I check for an update?

1. Open **Settings → Check for updates**. The player looks for a version list on GitHub. The check may be unavailable if GitHub is unreachable or the manifest is unavailable.
2. If your copy only shows **On GitHub**, use [Downloads](README.md#downloads) once. Newer builds show download progress, **Install update** or a QR code on Samsung and LG. On metered Android networks choose **Download update** if you want to use data.
3. Follow the update steps for [Samsung](guides/samsung.md), [LG](guides/lg.md), [Android TV](guides/android-tv.md), [Android mobile](guides/android.md), [Fire TV](guides/fire-tv.md) or [Windows](guides/windows.md). Install over the existing copy when possible.

If a download fails, check your free space and connection. Select **Retry update** to start again. A failed check does not deactivate the player. If your device cannot open the installer, use [Downloads](README.md#downloads) and your platform guide. Stop if your device warns that the file is unsafe or the signing identity has changed.

## Why is my library empty?

The player includes no channels or subscriptions. Add your authorized source from the sign-in screen or choose **Settings → Add another account**. Use **Xtream** for a server address plus username and password, **M3U** for a playlist URL, or **Stalker / MAG** for portal details supplied by your provider.

## Why does sign-in fail?

Check the source type, protocol, port, path and accidental spaces. Use HTTPS when available. Verify the device date, time and internet connection. If access has expired or the provider requires a particular portal identifier, contact the provider privately. No Tmsa7 activation code or payment is needed.

## Why does playback stall or show a black screen?

Try a second item from the same source. If only one fails, the stream or its format may be the cause. If several fail, close other streams, reconnect to your network and restart the player. Check your provider’s simultaneous connection limit. If playback consistently fails after seeking, record the approximate position and button sequence for a report.

## Why does Live TV stay black or keep reconnecting on Windows?

Check the version on the update button. On **2.18.8 or later**, select **Check for updates** and then **Install update** once the download finishes. Version 2.18.7 can only check for updates. Use the [Windows installer](guides/windows.md) once to enable in-app downloads.

Live TV picks a compatible format automatically. The player remembers the last format that worked for each account. If a channel fails, close other streams on the same account and try it again. Signed M3U links keep their original parameters.

On Windows **2.18.17**, hover over the error beside the channel name for more detail about the failed playback step. Only share the version, short code and step. If all live channels started failing with **TLS** in Windows 2.18.15, update first. Supported streams now use a separate playback ticket automatically and preserve your original HTTP port.

- **HTTP 401 or 403** means the server or an intermediary declined the request. Confirm live access with your provider privately.
- **HTTP 459 COUNTRY** indicates an explicit location restriction returned by the service. Playback settings cannot change access permissions. Ask the provider whether the stream is available for your connection.
- **HTTP 459** has no [standard meaning](https://www.iana.org/assignments/http-status-codes). Live TV tries compatible routes at startup. If all fail, check live access and the supported output format with your provider. Avoid repeated reconnects.
- **HTTP 404** means a requested resource was unavailable. The playback step distinguishes a channel request from a missing playlist or segment.
- **HTTP 429** means the server is limiting requests. Wait before trying again.
- **DNS, NETWORK, PROXY or TIMEOUT** indicates a connection problem. Check whether other channels or networks behave differently.
- **TLS or ACCESS_DENIED** indicates a secure connection or access problem. Keep certificate checks and Windows security protections enabled.
- **HTTPS-CREDENTIALS** means the player stopped a redirect that might expose account details. **HOST** means the server changed, **PORT** means the service port changed and **ENCODING** means the player could not safely interpret the link. All six players can automatically try more paths on the original provider for eligible Xtream channels. Samsung and LG may display a general playback error when the TV hides the redirect. Windows, Android and Fire TV can use eligible provider-issued tickets for redirected channels. Samsung and LG can use independent HTTPS tickets from the channel list. If the service requires a password on an unrelated server, ask for a standalone playback link. Signing in again may still reach the same redirect. **HTTPS-DESTINATION** indicates a restricted address. **HTTPS-LOOP**, **HTTPS-CHAIN** and **HTTPS-POLICY** indicate a loop, restricted redirect chain or disallowed request type. Keep your original URL and request an end-to-end HTTPS stream if needed.
- **HTTPS** means a secure request led to an HTTP destination the player could not follow safely. Eligible live media redirects work automatically. Keep your original account URL and ask your provider for an HTTPS feed if the error continues.
- **FORMAT or DECODE** indicates that the player could not read or decode the media. Check whether your provider offers an alternative format.

For support, include the app version, the short code and whether other channels work. Keep stream URLs, credentials and provider details private.

## Why are subtitles missing?

Check the player’s subtitle menu for a built-in track. Availability depends on the title and device. If online search is offered, verify the language, title, season and episode. An external service may be unavailable or have no match. See [Privacy](PRIVACY.md) before using online search.

## What if installation fails or the app disappears?

- [Samsung](guides/samsung.md) — For direct installation, set **Host PC IP** to the installer device’s address. For [TV-Store](guides/samsung.md#optional-tv-store-setup), arm it first, then switch to `127.0.0.1` and restart the TV. If an update asks to remove the app, cancel and [check your certificate and settings](guides/samsung.md#keep-your-accounts-when-updating).
- [LG](guides/lg.md) — Check the Developer Mode timer. Press **EXTEND** while time remains. If the session has expired and the app disappeared, re-enable Developer Mode and reinstall.
- **Android or Fire TV** — Check the APK edition. Fire TV models running Vega OS cannot use APKs. If a debug build is already installed, its signature may conflict with the release build.
- [Windows](guides/windows.md) — Choose the x64 EXE on a compatible PC. This build uses a self-signed test certificate. If Windows blocks it or warns about the publisher, stop. Keep Windows security protections enabled.

## What if a checksum is wrong?

Do not open or install the file. Check the filename and version against the checksum list from the same release. Download the original file again. If it still differs, keep the file closed and follow the [private reporting steps](SECURITY.md).

## How do I protect my profiles?

Keep your original provider details somewhere private. Profiles are stored locally. Stop if an update asks you to uninstall, erase data or replace a conflicting signature. If data has already been cleared, add the source again using your provider’s details.

Still stuck? Follow the [support steps](SUPPORT.md) without sharing credentials, playlist URLs or device identifiers.
