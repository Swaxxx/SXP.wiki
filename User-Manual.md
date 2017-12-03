# What we need
* Linux (preferably a Debian distribution) : because a lot of the examples are for this set up. 
* `ethereum` package : to create a wallet and download an [Ethereum](https://github.com/Swaxxx/SXP/wiki/Solidity) [blockchain](https://github.com/Swaxxx/SXP/wiki/Ethereum) with **Geth version 1.7.x**.
* A [Solidity](https://github.com/Swaxxx/SXP/wiki/Solidity) compiler to compile our [Smart Contract](https://github.com/Swaxxx/SXP/wiki/Smart-Contract).

# Linux Installation

## Linux
If you haven't used Linux before, don't worry, you'll use the command line and only need to know a few commands.

It’s free and pretty easy to setup an [Oracle VM using Ubuntu](https://askubuntu.com/questions/142549/how-to-install-ubuntu-on-virtualbox) on Windows. When you do it, make sure you allocate at least 150GB of virtual hard drive because the Ethereum node will take a lot of this. Also install the [guest additions](https://askubuntu.com/questions/22743/how-do-i-install-guest-additions-in-a-virtualbox-vm). If you already have VM installed, you are probably don't give enough space so you’ll you need to [resize the virtual drive](https://askubuntu.com/questions/101715/resizing-virtual-drive).

## Ethereum
```
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

# Windows Installation
* Download Geth 1.7.x for Windows from https://geth.ethereum.org/downloads/
* Install Geth

***

# Tutorials
## [Tutorial : Mining and Smart Contract with Geth, in a test blockchain](https://github.com/Swaxxx/SXP/wiki/Tutorial-Geth)
## [Tutorial Advanced tutorial : Deploy a Smart Contract from Java code with Web3j](https://github.com/Swaxxx/SXP/wiki/Tutorial-Web3j)

# Usage
* Create an account as described [here](https://github.com/Swaxxx/SXP/wiki/Tutorial-Geth).
* Start Geth listening by typing : ```geth --syncmode="light" --rpc --rpcaddr "127.0.0.1" --rpcport "8545"```
* Launch BlockChainEstablisherTest (didn't work because of dependencies issue, described [here](https://github.com/Swaxxx/SXP/wiki/TODO#fix-dependencies-conflict-of-bouncycastle-when-importing-web3j-library).
