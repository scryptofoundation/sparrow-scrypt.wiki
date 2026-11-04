MWEB (MimbleWimble Extension Blocks) gives Litecoin confidential amounts and stealth addresses. In Sparrow-Scrypt a Litecoin wallet can have a private MWEB wallet next to its public one.

## Public and Private tabs

A Litecoin wallet with MWEB shows two tabs down its left edge: Public and Private. Both come from the same seed, or the private one can be a separate seed linked to the public wallet. The Transactions view shows the public, private and total balance.

![A Litecoin wallet with Public and Private tabs](https://github.com/scryptofoundation/sparrow-scrypt/raw/main/docs/images/litecoin-transactions.png)

## Moving coins

- **Move to Private** fills in a send from the public wallet to the wallet's own MWEB address (a peg-in). Change stays public.
- **Move to Public** does the reverse (a peg-out). Change stays private.

Both open the Send view filled in; you choose the amount and fee and sign as usual.

![Move to Private](https://github.com/scryptofoundation/sparrow-scrypt/raw/main/docs/images/mweb-move-to-private.png)

## View keys

The private wallet's view key can be exported in Electrum-LTC's format, and Electrum-LTC MWEB view keys can be imported. A view key shows balances and history but cannot spend.

## Explorers

Confidential MWEB transactions open on mwebexplorer.com; ordinary and peg transactions open on litecoinspace.org.
