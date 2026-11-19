## The coins

| Coin | Ticker | Script types | Extras |
| --- | --- | --- | --- |
| Litecoin | LTC | Legacy, Nested and Native Segwit, Taproot | [[Litecoin MWEB]]; [[Inscriptions]], runes and LTC-20 balances on the mainnet base chain; LitVM (a test network for now: tokens and NFTs) |
| Dogecoin | DOGE | Legacy | Inscriptions (view, send, Doginals mint), DRC-20 balances; coins carrying dunes held back |
| Pepecoin | PEP | Legacy | Inscriptions (view, send, Doginals mint), PRC-20 balances |
| Junkcoin | JKC | Legacy | Inscriptions (view, send, Doginals mint) with your own server or Built-in; junk-20 and junes balances with your own ord-junkcoin server |
| Bellscoin | BELLS | Legacy, Native Segwit | Inscriptions (view, send, mint), BEL-20 balances |
| Luckycoin | LKY | Legacy | Software keystores, smart cards, or the phone app in air-gapped mode: hardware wallets cannot sign Luckycoin (see below) |
| Dingocoin | DINGO | Legacy | |

## Luckycoin signatures

Since block 276500, Luckycoin nodes require a chain id in every signature. Sparrow-Scrypt signs Luckycoin that way from 2.5.7 beta 4 on; earlier betas did not, so their Luckycoin sends were refused. USB and air-gapped hardware wallets work the signature out themselves by Bitcoin's rule, so they cannot sign Luckycoin: the app stops with a message instead. Smart cards (Satochip, Keycard, Tapsigner) sign what the app works out, so they can.

To keep a Luckycoin seed off the computer, use [Sparrow-Scrypt Mobile](https://github.com/scryptofoundation/sparrow-scrypt-mobile) in air-gapped mode on a spare phone: it signs Luckycoin with the chain id (from 0.17.0 beta 3 on), and the desktop passes the transaction to it and takes it back by QR code.

## Public servers

With Server set to Public Server, each coin connects to one of these.

| Coin | Mainnet | Testnet |
| --- | --- | --- |
| Litecoin | Electrum: ltc.aftrek.org, electrum-ltc.bysh.me, electrum1.cipig.net, backup.electrum-ltc.org, l.fem.sh, fallacy.fiatfaucet.com, electrum.jhoenicke.de, electrum.jochen-hoenicke.de, electrum.petrkr.net, ltc.rentonisk.com, electrum.ltc.xurious.com | Electrum: electrum-ltc.bysh.me, electrum.ltc.xurious.com |
| Dogecoin | Electrum: doge.electrum1.cipig.net, doge.electrum2.cipig.net, dogecoin.stackwallet.com, doge.aftrek.org | None |
| Dingocoin | Electrum: seed1.dingocoin.com, seed3.dingocoin.com, elecx2.kmsoftware.org | None |
| Pepecoin | Esplora: peppool.space | Esplora: pepe-testnet-api.nintondo.io |
| Junkcoin | Esplora: junk-api.s3na.xyz, explorer.junk-coin.com (read only, cannot broadcast) | Esplora: jkc-testnet-api.s3na.xyz |
| Luckycoin | Esplora: luckyscan.org | None |
| Bellscoin | Esplora: api.nintondo.io | None |

A public server sees your addresses and balance. For privacy, use your own.

## Your own server

Settings > Server takes, per coin:

- a Litecoin Core node (Litecoin only),
- an Electrum server (ElectrumX, Fulcrum or electrs), or
- an Esplora API.

Each coin keeps its own setting, so Litecoin can use your node while Pepecoin uses the public server. Tor and proxies work for every connection.

## Inscription servers

Settings > Server > Inscriptions: Public, Your own or Built-in. Public reads ordinalslite.com for Litecoin and Nintondo for Dogecoin, Pepecoin and Bellscoin. Junkcoin has no public indexer, so it uses your own ord-junkcoin server or Built-in. See [[Inscriptions]], including how to run your own Litecoin indexer.
