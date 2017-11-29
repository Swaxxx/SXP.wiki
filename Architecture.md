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

This class provides usefull static functions relatives to Ether transaction, like :
* Transfer Wei from an account to another with the function `transferWei()`.
* Get the receipt of your transaction with the result Hash with the function `getReceipt()`.

### File `TradeContract.java`

The TradeContract class is the SmartContract class that contains the ABI code of your Solidity source code.

The TradeContract.sol is :

```js
pragma solidity ^0.4.13;

contract Trade {
    struct Member {
        address add;
        string item;
        bool signed;
    }

    Member public member1;
    Member public member2;
    string public clauseA;
    string public clauseB;
    address public sender;

    function Trade(address add1, address add2, string item1, string item2, string clause1, string clause2) public {
        sender = msg.sender;
        require((msg.sender == sender) || (member1.add != add1));
        
        member1.add = add1;
        member1.item = item1;
        member2.add = add2;
        member2.item = item2;
        clauseA = clause1;  
        clauseB = clause2;
        
    }
    
    function getSender() public returns(address add) {
        return sender;
    }
    
    function sign() public {
        sender = msg.sender;
        if (member1.add == sender) {
            member1.signed = true;
        }
        else if (member2.add == sender) {
            member2.signed = true;
        }
        else {
            revert();
        }
    }
    
    function getAdd1() constant public returns(address add) {
        return member1.add;
    }
    
    function getAdd2() constant public returns(address add) {
        return member2.add;
    }
    
    function getItem1() constant public returns(string item) {
        return member1.item;
    }

    function getItem2() constant public returns(string item) {
        return member2.item;
    }
    
    function isSigned() constant public returns(bool signed) {
        if (sender == member1.add || sender == member2.add) {
            return (member1.signed && member2.signed);
        }
        else {
            revert();
        }
    }
    
    function getClauseA() constant public returns(string clause) {
        return clauseA;
    }
    
    function getClauseB() constant public returns(string clause) {
        return clauseB;
    }
}
```

It inherit of the Contract class. 
Each contract class that inherit of Contract class contains one function for each function in the Solidity source code. For example, in the TradeContract.sol, there are the function :

`function isSigned() constant public returns(bool signed)`

that checked if the contract is signed. The corresponding function in our Java contract is therefore :

`public RemoteCall<Bool> isSigned()`

where the called is :

`contract.getContract().sign().send().getValue()` to get the boolean value.

The get a `contract` object, we have to deploy the contract as following :

```java
contract = TradeContract
    .deploy(
        web3j, 
        credentials, 
        EthereumConstants.GAS_PRICE, 
        EthereumConstants.GAS_LIMIT_GREETER_TX,
        BigInteger.ZERO, 
        part1,
        part2,
        new Utf8String(item1),
        new Utf8String(item2),
        new Utf8String(clause1),
        new Utf8String(clause2))
    .send();
```

### File `TradeSignatureVerifier.java`



### File `TradeSigner.java`