## Overview

The go-ethereum client is commonly referred to as geth, which is the the command line interface for running a full ethereum node implemented in Go. By installing and running geth, you can take part in the ethereum frontier live network and :
* mine real ether
* transfer funds between addresses
* create contracts and send transactions
* explore block history
* and much much more

## Choosing a client

See : http://ethdocs.org/en/latest/ethereum-clients/choosing-a-client.html

## Blockchain sync node
Geth can sync blockchain with three different modes :
* full : It download the full blockchain copy
* fast : Instead of processing the entire block-chain one link at a time, and replay all transactions that ever happened in history, fast syncing downloads the transaction receipts along the blocks, and pulls an entire recent state database.
* light : see [Ethereum Light Client](https://github.com/Swaxxx/SXP/wiki/Ethereum-Light-Client)

## Links
* Website : http://ethereum.github.io/go-ethereum/
* GitHub : https://github.com/ethereum/go-ethereum
* Wiki : https://github.com/ethereum/go-ethereum/wiki/geth
* Gitter : https://gitter.im/ethereum/go-ethereum