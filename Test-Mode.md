Test mode runs the app on each coin's test network, with coins that have no value. Use it for anything you are trying for the first time.

## Turning it on

Tools > Restart In > Testnet restarts the app on the test networks, and Tools > Restart In > Mainnet goes back. You can also start it with `--network testnet`. The window shows Testnet at the top right while it is on.

Test mode keeps its own config and wallets, in a `testnet` subfolder of the app's home folder, so test wallets never mix with real ones.

## Which coins have public test servers

| Coin | Test mode |
| --- | --- |
| Litecoin | Public testnet servers, ready to use |
| Pepecoin | Public testnet server, ready to use |
| Junkcoin | Public testnet server, ready to use |
| Dogecoin | No public test server: point it at your own node, or test on mainnet with small amounts |
| Luckycoin | No public test server: your own node, or mainnet with small amounts |
| Bellscoin | No public test server: your own node, or mainnet with small amounts |
| Dingocoin | No public test server: your own node, or mainnet with small amounts |

Test coins come from each network's faucet, or from a node you run yourself.

## Regtest

`--network regtest` runs against a private chain on your own machine, for developers. Every coin works there with your own node and an Electrum or Esplora server in front of it.
