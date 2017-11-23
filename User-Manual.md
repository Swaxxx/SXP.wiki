# What we need
* Linux (preferably a Debian distribution) : because a lot of the examples are for this set up. 
* `ethereum` package : to create a wallet and download an [Ethereum](https://github.com/Swaxxx/SXP/wiki/Solidity) [blockchain](https://github.com/Swaxxx/SXP/wiki/Ethereum).
* A [Solidity](https://github.com/Swaxxx/SXP/wiki/Solidity) compiler to compile our [Smart Contract](https://github.com/Swaxxx/SXP/wiki/Smart-Contract).

# Installation

## Linux
If you haven't used Linux before, don't worry, you'll use the command line and only need to know a few commands.

It’s free and pretty easy to setup an [Oracle VM using Ubuntu](https://askubuntu.com/questions/142549/how-to-install-ubuntu-on-virtualbox) on Windows. When you do it, make sure you allocate at least 150GB of virtual hard drive because the Ethereum node will take a lot of this. Also install the [guest additions](https://askubuntu.com/questions/22743/how-do-i-install-guest-additions-in-a-virtualbox-vm). If you already have VM installed, you are probably don't give enough space so you’ll you need to [resize the virtual drive](https://askubuntu.com/questions/101715/resizing-virtual-drive).

## Ethereum
`sudo apt-get install software-properties-common`

`sudo add-apt-repository -y ppa:ethereum/ethereum`

`sudo apt-get update`

`sudo apt-get install ethereum`

# Tutorials

## First steps : play with Geth

### Syncing for the first time

In a console, run the command :

`geth --syncmode "fast" console`

You can change the `syncmode` as specified [here](https://github.com/Swaxxx/SXP/wiki/Geth#blockchain-sync-node).
The `console` parameter will start after the sync an interactive JavaScript environment.

You can attach an other console when typing the following command :

`geth attach`

You don't need the `--rpc` flags for this as communication between these two `geth` instances will be done over the IPC protocol. The IPC protocol only runs within the local computer through a file descriptor. The RPC protocol can be used for communication across different computers.

https://github.com/Swaxxx/SXP/wiki/Geth#blockchain-sync-node

### Syncing after the first time

In console #1, run the command:

`geth console`

In console #2, run the following command to attach to the geth console instance above:

`geth attach`

### Account creation

We need to create an account to mine, and then get Ether.

`> personal.newAccount()`
`Passphrase:`
`Repeat passphrase:`
`“0xfd8547ebc55618de2daa43fa78d683c81968c3a9”`
`> personal.listAccounts`
`[“0xfd8547ebc55618de2daa43fa78d683c81968c3a9”]`

Don't loose your passphrase or your account will be lost !

You can access to a specified account with the array `eth.accounts`.

So we can check how much Ether we have like this :

`>eth.getBalance(eth.accounts[0])`

The answer is 0. To get Ether, we have to mine, even in a test environment.

`> exit`

***

## Quick tutorial : get your own private test blockchain for testing purpose

### Question : why using test blockchain and not the real one ?

Let's answer to this question with a presentation of some various networks that Geth can works with :
* Main : Full full network. Needs real Ether which can take a long time to mine. Takes hours to a fast sync for the first time.
* Testnet : Test network which you can get free Ether or mine it quickly. Takes hours to do a fast sync for the first time.
* Dev : Local network which you can mine on very quickly (almost immediately). No sync required so you can start working quickly. Downside is that it would not have any contracts that are deployed by Ethereum or other developers.

### Setting up Testnet to sync

Let's set up Testnet to sync and in the meantime we can set up Dev to on our first contract.

Open a new terminal and type :

`geth --testnet --fast --cache=512 console`

This will start Geth up in fast sync mode and it will start downloading the Blockchain. It has completed the sync when it has downloaded the latest header. You can check the latest header on the testnet here and then run this command in the geth console :
`> web3.eth.blockNumber`

You can increase the cache size if you have enough RAM in order to reduce sync time.

### Mining

We can mine in two different ways :
* Start a new terminal like this :

`geth --datadir ./.ethereum/devnet --dev --mine --minerthreads 1 --etherbase 0`

where :
* `minethreads` is the number of CPU cores to use, 
* `etherbase` is which account to send the Ether too (0 being first in the list from `eth.accounts[0]`).

* In the previous console type : 
`miner.start(8)` to start and `miner.stop()` to stop, where `8` is the number of threads.

Let's work this miner, and open a new terminal.

Connect to the client that is running through the miner :

`geth --datadir ./.ethereum/devnet --dev attach ipc:./.ethereum/devnet/geth.ipc`

and then type like before how much Ether we have :
`> eth.getBalance( eth.accounts[0] )`
`<a big number>`

***

## Advanced tutorial : deploy a Smart Contract from Java code with [Web3j](https://github.com/Swaxxx/SXP/wiki/Web3j)
