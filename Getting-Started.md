Start in [[Test Mode]] if you can. Everything below works the same way there.

## Create a wallet

File > New Wallet, give it a name and pick its coin. Each wallet belongs to one coin for its whole life; open as many wallets as you like, one tab each.

![Choosing the coin for a new wallet](https://github.com/scryptofoundation/sparrow-scrypt/raw/main/docs/images/new-wallet-coin.png)

Then choose how the keys are made: a new seed (write the words down and keep them offline), an existing seed, or a hardware wallet. Give the wallet a password so its file is encrypted on disk. To bring in a wallet from another app, see [[Importing Wallets]].

## Connect

The toggle at the bottom right connects the app. Each coin uses its own server: the public ones listed in [[Coins and Servers]], or your own. Settings > Server shows and changes them.

![Server settings](https://github.com/scryptofoundation/sparrow-scrypt/raw/main/docs/images/server-settings.png)

## Receive

The Receive view shows the wallet's next unused address with its QR code. Get Next Address gives a fresh one.

![Receive](https://github.com/scryptofoundation/sparrow-scrypt/raw/main/docs/images/litecoin-receive.png)

## Send

The Send view takes an address, an amount and a fee. Create Transaction shows exactly which coins are spent and where every output goes; check it, then sign and broadcast. You can also save the unsigned transaction as a PSBT and sign it elsewhere, such as on a hardware wallet or the Android app.

![Send](https://github.com/scryptofoundation/sparrow-scrypt/raw/main/docs/images/litecoin-send.png)

## Transactions, addresses and coins

Transactions lists the wallet's history and balance. Addresses and UTXOs show every address and coin, which you can label and choose by hand when sending (coin control).

![A Pepecoin wallet](https://github.com/scryptofoundation/sparrow-scrypt/raw/main/docs/images/pepecoin-transactions.png)
