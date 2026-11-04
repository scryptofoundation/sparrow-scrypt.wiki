Downloads are on the [Releases](https://github.com/scryptofoundation/sparrow-scrypt/releases) page.

| System | File |
| --- | --- |
| Windows 10 and 11, x64 | `Sparrow-Scrypt-2.5.7.zip` |
| Linux x64 | `sparrowscryptwallet-2.5.7-x86_64.tar.gz` |
| macOS 11 or later, Apple Silicon | `Sparrow-Scrypt-2.5.7-macos-aarch64.zip` |
| macOS 11 or later, Intel | `Sparrow-Scrypt-2.5.7-macos-x86_64.zip` |

## Check the download

Each release has a `SHA256SUMS.txt`. Compare your file's checksum with the line for it:

- Windows (PowerShell): `Get-FileHash .\Sparrow-Scrypt-2.5.7.zip`
- macOS: `shasum -a 256 Sparrow-Scrypt-2.5.7-macos-aarch64.zip`
- Linux: `sha256sum sparrowscryptwallet-2.5.7-x86_64.tar.gz`

If they differ, don't run the file.

## Open the app

The builds are not code-signed yet, so each system warns the first time.

- **Windows:** unzip and run `Sparrow-Scrypt\Sparrow-Scrypt.exe`. If SmartScreen stops it, choose More info, then Run anyway.
- **macOS:** unzip and move `Sparrow-Scrypt.app` to Applications. The app is not notarized, so macOS blocks it until you clear the download flag once in Terminal:
  `xattr -dr com.apple.quarantine /Applications/Sparrow-Scrypt.app`
  Then open it as usual.
- **Linux:** extract and run `Sparrow-Scrypt/bin/sparrow`.

## Where your data lives

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\Sparrow-Scrypt` |
| macOS and Linux | `~/.sparrow-scrypt` |

The config file, the log (`sparrow.log`) and your wallets are kept there. Test networks keep theirs in subfolders (`testnet`, `regtest`). Wallet files are encrypted when you give the wallet a password.
