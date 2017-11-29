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

### File `EthereumContract.java`

### File `EthereumCurrencyUtils.java`

### File `EthereumTransactionUtils.java`

### File `TradeContract.java`

### File `TradeSignatureVerifier.java`

### File `TradeSigner.java`