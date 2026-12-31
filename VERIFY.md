# Optional file check

[All devices](README.md#downloads) · [Release history](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases)

You can install the player directly from the [device guide](README.md#downloads). Only follow these steps if you want to check the downloaded file for changes.

Download the installer and [SHA256SUMS.txt](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest/download/SHA256SUMS.txt) from the **same release** in [Khaldoun96/Tmsa7-Player-Releases](https://github.com/Khaldoun96/Tmsa7-Player-Releases/releases/latest). Verify on the computer before sending a package to your TV. If your download manager added a number to the filename, use the actual filename in the command.

## Windows

Open PowerShell in your Downloads folder. This example checks the Windows installer. Replace the filename for a different platform.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Tmsa7-Player-windows.exe'
```

## macOS

In Terminal, change to the folder containing the file. This example checks the LG package.

```sh
shasum -a 256 Tmsa7-Player-lg.ipk
```

## Linux

In a terminal, open the download folder. This example checks the unsigned Samsung package **before** TV signing.

```sh
sha256sum Tmsa7-Player-samsung.wgt
```

## Compare the result

Find the same filename in the checksum list and compare all 64 characters. Uppercase and lowercase letters count as the same character.

- **Match** — The bytes match that release list. A checksum cannot prove who published the file. Pay attention to system warnings and the [installation guide](README.md#downloads).
- **Mismatch** — Stop. Check the version and filename, then download both files again from the same GitHub release. If they still differ, follow the [private reporting instructions](SECURITY.md).

Samsung signing changes the file, so a personalized WGT will have a different hash.
