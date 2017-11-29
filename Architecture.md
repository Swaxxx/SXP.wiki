For the complete architecture of the project, [see](https://github.com/pja35/SXP/wiki/Architecture).

## Folders & files

### `src/main/java` : the backend
* `crypt/signatures/EthereumSignature.java` : Ethereum signature
* `crypt/signatures/EthereumSigner.java` : Ethereum signer to sign contract
* `model/entity/EthereumKey.java` : Ethereum key to access an account
* `protocol/impl/BlockChainEstablisher.java` : At the top of the exchange of an SXP contract 
* `protocol/impl/blockChain/*` : The implementation of the BlockChainEstablisher

### `src/test/java`
* `protocol/impl/blockChain/*` : Some tests

## Diagrams

### Diagram of contract signing process

![](https://github.com/Swaxxx/SXP/blob/master/OwnDocuments/Diagrams/SequenceDiagram_BlockchainSyncTest_Simplified.png)

### Diagram of classes architecture

![](https://github.com/Swaxxx/SXP/blob/master/OwnDocuments/Diagrams/OldProjectEthereumJ/ClassDiagram_BlockChain.png)

## Module `protocol/impl/blockChain/*`

### File `BlockChainContract.java`

The blockchain contract is the bridge between the SXP contract and the Ethereum Smart Contract.
The user specify a ContractEntity that contains all the clauses and parties of the SXP contract and set a EthereumSigner, that deals with the Ethereum SmartContract.

### File `EthereumAccountUtils.java`

This util class contains some static functions relatives to the Ethereum account management.

It's possible to :
* Ensure that an account have enough Ether to deploy the contract with the function `ensureFunds()`.
* Get all accounts owned by this Ethereum client that we're connected to with the function `getAccounts()`.
* Get a specific account by specify the index of the accounts list with the function `getAccount()`. 

### File `EthereumConstants.java`

This file contains static constants used during the Ethereum connection.

* `CLIENT_IP` and `CLIENT_PORT` specify the Ethereum Client to connect (By default, for Geth it's localhost and 8545).
* `GAS_PRICE` specify how many gas the contract deployement cost.
* `GAS_LIMIT_ETHER_TX` and `GAS_LIMIT_GREETER_TX` specify the min and max Ether for deployement cost. Note that if doesn't paid enough, no miner will take in charge your contract.
* `CONFIRMATION_ATTEMPTS` and `SLEEP_DURATION` are necessary because sometimes a transaction failed and we have to retry.
* `EXT_SOLIDITY`, `EXT_BINARY` and `EXT_ABI` are some extensions for your Smart Contract.

### File `EthereumContract.java`

This class manage the TradeContract lifecycle, by compile and deploy the contract.
(The compilation isn't implemented yet and are currently doing manually).

### File `EthereumCurrencyUtils.java`

This class provides some usefull static functions relatives to Ether manipulations, like :
* Get your coinbase with the function `getCoinbase()`.
* Get your balance in Ether with the function `getBalanceEther()`.
* Get your balanche in Wei with the function `getBalanceWei()`.
* Get your nonce (a meaningless value in a block which can be adjusted in order to try to satisfy the proof of work condition) for a specific address with the function `getNonce()`.
* Convert Wei to Ether and vice versa with functions `weiToEther()` and `etherToWei()`.

### File `EthereumTransactionUtils.java`

### File `TradeContract.java`

### File `TradeSignatureVerifier.java`

### File `TradeSigner.java`