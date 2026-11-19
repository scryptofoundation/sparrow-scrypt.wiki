Inscriptions are files written into a coin's chain and held by a single output; runes are tokens held the same way. Spending such an output by accident loses what it holds, so the app protects them.

On Litecoin, ordinals (inscriptions) and runes live on the mainnet base chain only: not in MWEB, and not on LitVM (LitVM NFTs are a separate thing, shown in the LitVM tab). Test networks have no public inscription indexer; there the check works only with your own.

## The inscription check

Every wallet on Litecoin, Dogecoin, Pepecoin, Bellscoin and Junkcoin checks its outputs for inscriptions and tokens, so they are not spent by accident. Choose where the check asks in Settings > Server > Inscriptions:

- **Public:** the coin's public indexer, the default where one exists: ordinalslite.com for Litecoin, Nintondo for Dogecoin, Pepecoin and Bellscoin. The indexer sees the outputs it is asked about, and the app says so once.
- **Your own:** your own ord server (ord-litecoin, ord-dogecoin, ord-junkcoin and the like).
- **Built-in:** on-chain through your wallet server only, with no indexer. Junkcoin has no public indexer, so it uses Your own or Built-in.

The built-in tracker runs in every mode and checks what an indexer says: it catches reorgs and inscriptions an indexer missed. Only a complete check counts. The UTXOs tab shows each output's check, and you can ask for a deeper check of one output.

## Your own Litecoin indexer

Your own takes the address of your own ord-litecoin server. Index runes as well (`--index-runes`), so the app can read rune balances and protect the outputs that hold them. ord runs next to your own Litecoin node.

Indexing the chain from scratch takes days. A faster start is a ready-made index published by a third party, The Doginals Explorer: https://github.com/thedoginalsexplorer/liteord-bootstrap. It is an ord-litecoin 0.20.1 index built with `--index-runes --index-addresses`, at block 3,214,872 as of its first release. You build ord from the source in that repository, check the snapshot against its checksums and your node, and run it with exactly the flags its README gives.

Trust it only as far as you trust its publisher. You can check that the snapshot ends at a real block of your node, but nothing proves the index itself is right, and the app relies on the indexer to know which outputs hold inscriptions or runes. A wrong index could let such an output be spent as plain money. Where you hold collectibles of real value, build the index yourself. The snapshot is not made or checked by Scrypt Foundation.

## What it does

- The Collectibles view shows each inscription with a preview, and rune balances on Litecoin.
- Outputs holding an inscription or rune are kept out of every spend until you release them.
- Outputs not shown clean are held back from automatic coin selection.
- Send an inscription or rune from the Collectibles view, including inscriptions the tracker found (shown with their mint block when there is no inscription number). These sends never use RBF, so a fee bump cannot drop what you are sending.

## By coin

| Coin | View | Send | Mint | Token balances |
| --- | --- | --- | --- | --- |
| Litecoin | Inscriptions and runes | Yes | Inscriptions and runes; etch runes | LTC-20 (mainnet, from Litescribe) |
| Dogecoin | Yes | Yes | Doginals | DRC-20 (dunes: held back, balances not shown yet) |
| Pepecoin | Yes | Yes | Doginals | PRC-20 |
| Bellscoin | Yes | Yes | Inscriptions | BEL-20 |
| Junkcoin | With Your own or Built-in | Yes | Doginals | junk-20 and junes, with your own ord-junkcoin server |

## Minting Doginals and on Bellscoin

Dogecoin, Pepecoin and Junkcoin mint Doginals, in batches. A long Doginals chain is read in order, the mint record is kept until the last step confirms, and End mint can forget or recover a mint. Bellscoin mints inscriptions. Every mint asks for its destination, keeps it across a resume, and shows the coin's fee unit.

## Minting on Litecoin

Minting runs through the seed's Taproot wallet. You choose when to sign each reveal; an unfinished mint is kept and can be resumed after a restart. From the MWEB private wallet, minting is three guided steps: peg the exact amount out to the Taproot wallet, then mint from there.
