An `EthereumTransaction` is an object with the following properties:

* (String) `hash`: The unique hash of this transaction.
* (Number) `transactionIndex`: This transaction's position in the block.
* (String) `blockHash`: The block where this transaction is in.
* (Number) `blockNumber`: The block where this transaction is in.
* (Number) `nonce`: The amount of transactions the sender has sent before to this one.
* (AddressString) `from`: The address which submitted this transaction.
* (AddressString) `to`: The transaction's recipient.
* (BigNumber) `value`: The amount of wei sent.
* (Number) `gas`: The gas provided for this transaction.
* (BigNumber) `gasPrice`: The amount of wei spent on this transaction per gas unit.
* (Buffer) `input`: Data sent in this transaction.
* (Number) `v`: ECDSA recovery id
* (Bytes) `r`: ECDSA signature r
* (Bytes) `s`: ECDSA signature s