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
* `full` : It download the full blockchain copy
* `fast` : Instead of processing the entire block-chain one link at a time, and replay all transactions that ever happened in history, fast syncing downloads the transaction receipts along the blocks, and pulls an entire recent state database.
* `light` : see [Ethereum Light Client](https://github.com/Swaxxx/SXP/wiki/Ethereum-Light-Client)

### `fast` behaviors
You should only need to run `geth` in fast mode for the first time. The fast option will not sync the blocks any faster after the first time.

When you run `geth` for the first time without the fast parameter, `geth` may take a few days to download the blockchain from other computers over the Internet - this time depends on the speed of your network connection and your computer CPU. 

If you do use `geth` fast for the first time in your fresh installation, `geth` fast will take several hours to download the blockchain - again this would depend on your network connection and your CPU.

After your initial download of the blockchain using `geth` fast, you only run `geth` without the fast parameter. The synching now will be fast as only the new blocks need to be download from other Ethereum nodes over the Internet and they are being produced at an average rate of about one block every 14 to 15 seconds.

`geth` fast is **NOT** for mining. It is just the first step of downloading a copy of the blockchain. You will subsequently need a continuously syncing copy of the blockchain if you want to mine.

Note : The commands `geth --full`, `geth --fast` and `geth --light` are now (Geth v1.7.x) deprecated and it should replace respectively by `--syncmode "full"`, `--syncmode "fast"` and `--syncmode "light"`.

To see how to sync blockchain with Geth, [see](https://github.com/Swaxxx/SXP/wiki/User-Manual#first-steps--play-with-geth).

### `light` behaviors
As it's said in the documentation and when light sync is started, the light node is an experimental feature, so it comes with some issues.

* If you have the error message `Failed to retrieve current release`, it doesn't means that the blockchain is corrupted and your not stuck at `IPC endpoint opened` : sometimes it just takes time to begin sync (between 2 and 20 minutes for me, depending of the blockchain).
* If the sync is interrupted before the end, sometimes you have to clean the database before restart, or it will not re-sync anymore.
* On slow machines the sync never finished : it delete some part of the blockchain and restart.  

## Blockchain locations

The blockchain data, by default, is stored in the following locations :
* Mac : ~/Library/Ethereum/
* Linux : ~/.ethereum/
* Windows : %APPDATA%\Ethereum\

And then, the folder Ethereum ou .ethereum can contains one of the following :
* geth/chaindataType,
* devnet/geth/chaindataType,
* testnet/geth/chaindataType,

where chaindataType is chaindata or lightchaindata, depending of the sync mode.

To reset the blockchain, delete the contents of the directory above, or move it to another location and when you avec usccessfully synced your data then delete the old copy.

Once the data in the `chaindata` directory is removed, you should be able to use the fast sync mode again.

## Links
* Website : http://ethereum.github.io/go-ethereum/
* GitHub : https://github.com/ethereum/go-ethereum
* Wiki : https://github.com/ethereum/go-ethereum/wiki/geth
* Gitter : https://gitter.im/ethereum/go-ethereum