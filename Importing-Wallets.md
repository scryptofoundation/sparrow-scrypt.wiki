File > Import Wallet lists every source the app can read.

![Import Wallet](https://github.com/scryptofoundation/sparrow-scrypt/raw/main/docs/images/import-wallet.png)

## Seeds

- **Mnemonic Words (BIP39):** a 12 or 24 word seed from most wallets.
- **Cake Wallet:** Litecoin with its MWEB wallet, and Dogecoin.
- **Electrum:** Electrum-LTC wallet files and seeds, including MWEB view keys.

## Each coin's own wallet app

Each of these has its own row, with that app's derivation path and any built-in passphrase already filled in, so the first address matches the app's:

| Coin | App |
| --- | --- |
| Dogecoin | MyDoge |
| Pepecoin | Peppool |
| Dingocoin | Dingo browser wallet |
| Junkcoin | JunkieWally |
| Luckycoin | luckycoinwallet |
| Bellscoin | Nintondo (Native Segwit or Legacy) |

## Hardware wallets and other software

The rows inherited from Sparrow Wallet (Coldcard, Jade, Keystone, Passport, BSMS and others) still work for the coins the device supports. Most hardware wallets only know Litecoin and Dogecoin among these coins.

## Encrypted seed backup

When the app shows a wallet's seed words (from the wallet's Settings), Save Encrypted Backup writes a `.seedbackup` file, encrypted with its own password (Argon2id and AES-GCM). Import Wallet restores it. Keep that password apart from the file.

## The Android app

Tools > Link with Mobile pairs the desktop with the Android companion app by QR: push a wallet to the phone, receive one from it, and sync labels. The phone can also act as an air-gapped signer: New Wallet > Airgapped Hardware Wallet > Sparrow Mobile reads its account by QR. The Android app is not released yet.
