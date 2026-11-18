Inscriptions are files written into a coin's chain and held by a single output; runes are tokens held the same way. Spending such an output by accident loses what it holds, so the app protects them.

## Turning it on

Settings > Server > Inscriptions:

- **Off:** no checks. Outputs are not protected.
- **Public:** ordinalslite.com for Litecoin, Nintondo for Dogecoin, Pepecoin and Bellscoin.
- **Custom:** your own ord server. Junkcoin needs this (ord-junkcoin), since no public Junkcoin indexer is up.

## Your own Litecoin indexer

Custom takes the address of your own ord-litecoin server. Index runes as well (`--index-runes`), so the app can read rune balances and protect the outputs that hold them. ord runs next to your own Litecoin node.

Indexing the chain from scratch takes days. A faster start is a ready-made index published by a third party, The Doginals Explorer: https://github.com/thedoginalsexplorer/liteord-bootstrap. It is an ord-litecoin 0.20.1 index built with `--index-runes --index-addresses`, at block 3,214,872 as of its first release. You build ord from the source in that repository, check the snapshot against its checksums and your node, and run it with exactly the flags its README gives.

Trust it only as far as you trust its publisher. You can check that the snapshot ends at a real block of your node, but nothing proves the index itself is right, and the app relies on the indexer to know which outputs hold inscriptions or runes. A wrong index could let such an output be spent as plain money. Where you hold collectibles of real value, build the index yourself. The snapshot is not made or checked by Scrypt Foundation.

## What it does

- The Collectibles view shows each inscription with a preview, and rune balances on Litecoin.
- Outputs holding an inscription or rune are kept out of every spend until you release them.
- Outputs the server has not checked yet are spent last, and only with a warning.
- Send an inscription or rune from the Collectibles view. These sends never use RBF, so a fee bump cannot drop what you are sending.

## By coin

| Coin | View | Send | Mint |
| --- | --- | --- | --- |
| Litecoin | Inscriptions and runes | Yes | Inscriptions and runes; etch runes |
| Dogecoin | Yes | Yes | Planned |
| Pepecoin | Yes | Yes | Planned |
| Bellscoin | Yes | Yes | Planned |
| Junkcoin | With your own server | With your own server | Planned |

LTC-20 and the other coins' tokens (DRC-20 and Dunes, PRC-20, BEL-20, junk-20) are planned; until then, the protection holds outputs that may carry them.

## Minting on Litecoin

Minting runs through the seed's Taproot wallet. You choose when to sign each reveal; an unfinished mint is kept and can be resumed after a restart. From the MWEB private wallet, minting is three guided steps: peg the exact amount out to the Taproot wallet, then mint from there.
