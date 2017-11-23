# A distributed system

## Definition of Distributed Ledger
A distributed ledger is a consensus of replicated, shared, and synchronized digital data geographically spread across multiple sites, countries, and/or institutions.

## Definition of Blockchain
A blockchain is a type of distributed ledger, comprised of unchangable, digitally recorded data in packages called blocks.

## Blockchain vs. Distributed Ledger : What is the difference between the two ?
A blockchain is just one type of distributed ledger, not all distributed ledgers necessarily employ blocks or chain transactions.

Although the term ‘blockchain’ is used more frequently than ‘distributed ledger’ in discussions, a blockchain is only one of the many types of data structures that provide secure and valid achievement of distributed consensus. The bitcoin blockchain, which uses ‘Proof-of-Work Mining’, is the most publicly proven method used to achieve distributed consensus. However, other forms of distributed ledger consensus exist such as [Ethereum](https://github.com/Swaxxx/SXP/wiki/Ethereum), Ripple, Hyperledger, MultiChain, Eris, and other private enterprise solutions.

## Note
The first blockchain was the Bitcoin blockchain and it's name is Blockchain, but it should not be confused with the blockchain system in general.

***

# Blockchain synchronization : node types

## Blockchain sizes

The strength of a blockchain system is the faith that no one can modify this file, because "all" users have it. However, the size of the complete file is too big for all users can download it quickly.

Some examples :
* Bitcoin full node size : ~150GB (source : https://www.reddit.com/r/Bitcoin/comments/79r0m6/it_takes_only_150gb_and_28hours_to_set_up_a_full)
* Ethereum full node size : ~400GB (source : https://etherscan.io/chart/chaindatasizefull)
* Ethereum fast node size : ~30GB (source : https://etherscan.io/chart2/chaindatasizefast)
* Ethereum light node size : ~500MB (personal test)

Note that Ethereum chain size is bigger because there's the [Smart Contract](https://github.com/Swaxxx/SXP/wiki/Smart-Contract) sizes.

## Node types

* A **full** node is a complete copy of the blockchain and is able to verify all transactions since the beginning.
* A **Lightweight** node is only the a part of copy of the blockchain, in order that a light client, like a mobile app can use blockchain technology.