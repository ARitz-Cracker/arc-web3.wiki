Blocks in Ethereum make up a chain. The _blockchain_ hahahahahahaha
Anyway, in this documentation, `EthereumBlock` is an object with the following properties:
* (Boolean) `removed`: when the log was removed, due to a chain reorganization. `false` if it's a valid log.
* (Number) `logIndex`: The log index position in the block.
* (Number) `transactionIndex`: The transaction's block index from where this log was created from.
* ([TransactionHash](https://github.com/ARitz-Cracker/arc-web3/wiki/TransactionHash)) `transactionHash`: Hash of the transaction this log was created from. 
* (String) `blockHash`: Hash of the block where this log was in.
* (Number) `blockNumber`: The block number where this log was in.
* ([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)) `address`: Address from which this log originated.
* (String) `data`: Raw non-indexed data passed to the event. If you want something more useful, check out [EthereumContractEvent](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumContractEvent)
* (Array) `topics`: Raw indexed data passed to the event. 