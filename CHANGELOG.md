# Release notes

## v2026.12.31-2 · Automatic update checks

All editions check GitHub in the background. **Settings → Check for updates** checks immediately. Windows, Android and Fire TV verify and download newer installers automatically. On metered Android networks, start the download manually. Select **Install update** when ready. Samsung and LG offer a QR code for the correct package and still require Developer Mode.

**Upgrading from the first release?** Use the guide for your device and install this build once. Your existing button can only report that an update is available. Keep your existing installation and signing identity.

- [Samsung TV](guides/samsung.md) **1.7.23** — The unsigned WGT needs Developer Mode and signing for your TV. Keep the same author certificate for updates.
- [LG TV](guides/lg.md) **1.4.8** — The webOS IPK requires an active Developer Mode session. Extend the session before it expires.
- [Windows](guides/windows.md) **2.18.8** — The x64 NSIS installer uses a self-signed test certificate. Windows may block it or show an unverified publisher. Stop at a warning and keep protections enabled.
- [Android phones and tablets](guides/android.md) **1.2.4** — Signed APK for touch controls and landscape viewing.
- [Android TV and Google TV](guides/android-tv.md) **2.10.8** — Signed APK for remote navigation on Android TV devices.
- [Fire TV](guides/fire-tv.md) **1.0.11** — Signed APK for compatible Fire OS devices. Vega OS cannot run this package.

## First free release

Choose the guide for your device. Each edition has its own version number.

- [Samsung TV](guides/samsung.md) **1.7.22** — The unsigned WGT needs Developer Mode and signing for your TV. Keep the same author certificate for updates.
- [LG TV](guides/lg.md) **1.4.7** — The webOS IPK requires an active Developer Mode session. Extend the session before it expires.
- [Windows](guides/windows.md) **2.18.7** — The x64 NSIS installer uses a self-signed test certificate. Windows may block it or show an unverified publisher. Stop at a warning and keep protections enabled.
- [Android phones and tablets](guides/android.md) **1.2.3** — Signed APK for touch controls and landscape viewing.
- [Android TV and Google TV](guides/android-tv.md) **2.10.7** — Signed APK for remote navigation on Android TV devices.
- [Fire TV](guides/fire-tv.md) **1.0.10** — Signed APK for compatible Fire OS devices. Vega OS cannot run this package.

### How the first release worked

Choose **Settings → Check for updates** to check manually. When a release is available, use [Downloads](README.md#downloads) to install the matching edition. The three APKs are signed separately. An older debug build may reject the release signature. If asked to uninstall, stop and make sure you can restore your source details first.

## Release checks and limitations

The Windows installer uses Electron 45.8.3 and supports both current-user and all-users installations. Its local signing certificate does not establish a trusted Windows publisher. The three APKs use distinct release signing keys. The Samsung package contains no device certificate and must be signed for your TV.

The download files were checked locally. Installation, updates and playback have not been tested on every target device. Please read the guide for your device before installing.

See [First launch](SETUP.md) and [Troubleshooting](TROUBLESHOOTING.md).
