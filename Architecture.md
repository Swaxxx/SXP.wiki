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

## module `protocol/impl/blockChain/*`