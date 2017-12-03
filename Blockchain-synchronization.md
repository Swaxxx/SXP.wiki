## Overview

The strength of a blockchain system is the faith that no one can modify this file, because "all" users have it. However, the size of the complete file is too big for all users can download it quickly.

## Node types

* A **full** node is a complete copy of the blockchain and is able to verify all transactions since the beginning.
* A **lightweight** node is only the a part of copy of the blockchain, in order that a light client, like a mobile app can use blockchain technology.

## Some examples

* Bitcoin full node size : ~150GB ([source](https://www.reddit.com/r/Bitcoin/comments/79r0m6/it_takes_only_150gb_and_28hours_to_set_up_a_full))
* Ethereum full node size : ~400GB ([source](https://etherscan.io/chart/chaindatasizefull))
* Ethereum fast node size : ~7GB in 6 hours (source : personal test)
* Ethereum main blockchain in light mode size and time (sync with Geth) : ~1.8GB in 4 hours (source : personal test)
* Ethereum testnet blockchain in light mode size and time (sync with Geth) : ~800MO in ~ 1h30m (source : personal test)

## Note
* Ethereum chain size is bigger because there's the [Smart Contract](https://github.com/Swaxxx/SXP/wiki/Smart-Contract) sizes.
* Blockchains can be copied between computers and OS. But they must not be modified or they will be corrupted.

## Advises
* Don't use WIFI connection to sync blockchain, and prefer use Ethernet connection. If the connection isn't stable, the sync will never finish.
* The parameter of sync `--cache` is really important. More you have RAM and more you can increase his value. Increasing the value accelerate the sync.

## Examples of sync commands :
* Simple IPC sync with devnet blockchain : `geth --datadir ./.ethereum/devnet --dev attach ipc:./.ethereum/devnet/geth.ipc`
* RPC and mining at the same time in devnet blockchain : `geth --datadir ./.ethereum/devnet --rpc --rpcaddr "127.0.0.1" --rpcport "8545" --dev --mine --minerthreads 1 --etherbase 0`
* RPC and sync in light mode in devnet blockchain : `geth --syncmode="light" --rpc --rpcaddr "127.0.0.1" --rpcport "8545"`
* Sync in fast mode the testnet blockchain : `geth --testnet --syncmode "fast" --cache=512 console`
* Sync in light mode the testnet blockchain : `geth --testnet --syncmode "light" --cache=512 console`