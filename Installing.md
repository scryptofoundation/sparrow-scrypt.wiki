Downloads are on the [Releases](https://github.com/scryptofoundation/sparrow-scrypt/releases) page.

| System | Installer | Portable |
| --- | --- | --- |
| Windows 10 and 11, x64 | `Sparrow-Scrypt-2.5.7.msi` | `Sparrow-Scrypt-2.5.7.zip` |
| Linux x64 (Debian, Ubuntu) | `sparrowscryptwallet_2.5.7-1_amd64.deb` | `sparrowscryptwallet-2.5.7-x86_64.tar.gz` |
| macOS 11 or later, Apple Silicon | | `Sparrow-Scrypt-2.5.7-macos-aarch64.zip` |
| macOS 11 or later, Intel | | `Sparrow-Scrypt-2.5.7-macos-x86_64.zip` |

The Android app is a separate download: [Sparrow-Scrypt Mobile](https://github.com/scryptofoundation/sparrow-scrypt-mobile/releases).

## Check the download

Each release has a `SHA256SUMS.txt`. Compare your file's checksum with the line for it:

- Windows (PowerShell): `Get-FileHash .\Sparrow-Scrypt-2.5.7.msi`
- macOS: `shasum -a 256 Sparrow-Scrypt-2.5.7-macos-aarch64.zip`
- Linux: `sha256sum sparrowscryptwallet-2.5.7-x86_64.tar.gz`

If they differ, don't run the file.

## Open the app

- **macOS:** unzip, move `Sparrow-Scrypt.app` to Applications and open it. Since beta 3 the app is signed with a Developer ID (EquipNexus LLC) and notarized by Apple, so macOS opens it without a warning.
- **Windows:** run the `.msi` installer, or unzip the portable build and run `Sparrow-Scrypt\Sparrow-Scrypt.exe`. The Windows builds are not code-signed yet: if SmartScreen stops it, choose More info, then Run anyway.
- **Linux:** install the `.deb` with `sudo apt install ./sparrowscryptwallet_2.5.7-1_amd64.deb` and start Sparrow-Scrypt from your app menu, or extract the portable build and run `Sparrow-Scrypt/bin/sparrow`.

## Where your data lives

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\Sparrow-Scrypt` |
| macOS and Linux | `~/.sparrow-scrypt` |

The config file, the log (`sparrow.log`) and your wallets are kept there. Test networks keep theirs in subfolders (`testnet`, `regtest`). Wallet files are encrypted when you give the wallet a password.
