This is the bridge between your plebeian centralized computer and the Godly Ethereum network. (Node not included)

Right now HTTP, HTTPS, and WebSocket, and whatever happens to be in `window.ethereum` is supported.

```js
const Web3Connection = require("arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
```

Methods:
* [closeConnection](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#web3connectioncloseconnection)
* [listen](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promise-web3connectionlistenaddressstring-address-array-topics-number-fromblock-number-toblock-function-callback)
* [unlisten](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#web3connectionunlistenaddressstring-address-array-topics-function-callback)
* [clientVersion](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisestring-web3connectionclientversion)
* [keccak256](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisebuffer-web3connectionkeccak256buffer)
* [networkID](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectionnetworkid)
* [networkPeerCount](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectionnetworkpeercount)
* [protocolVersion](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectionprotocolversion)
* [isSyncing](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseboolean--syncstatus-web3connectionissyncing)
* [isMining](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseboolean-web3connectionismining)
* [coinbase](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseaddressstring-web3connectioncoinbase)
* [gasPrice](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisebignumber-web3connectiongasprice)
* [blockNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectionblocknumber)
* [getTransactionCount](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectiongettransactioncountaddressstringnumber)
* [getBlockTransactionCount](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectiongetblocktransactioncountstring--number)
* [getUncleCount](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectiongetunclecountstring--number)
* [getCode](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisebuffer-web3connectiongetcodeaddressstring)
* [sendRawTransaction](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisestring-web3connectionsendrawtransactionbuffer)
* [getBlock](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseethereumblock-web3connectiongetblockstring--number)
* [getTransaction](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseethereumtransaction-web3connectiongettransactionstring--numbernumber)
* [getTransactionReceipt](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseethereumtransactionreceipt-web3connectiongettransactionreceiptstring)
* [getUncle](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseethereumblock-web3connectiongetunclestring--numbernumber)

***
## Web3Connection.closeConnection()

Closes this connection and stops listening to any events.
You should really call this if you're terminating your program otherwise it'll hang.

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)() Web3Connection.listen([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString) address, Array topics, Number fromBlock, Number toBlock, Function callback)

Listens for events happening on the blockchain.

* `address` can be `null`, you'll just be listening to every address.
* `topics` an array encoded like the following examples. If an event with indexed topics `[A, B]` is emitted,the following topic arrays will match:
  * `[]` "anything"
  * `[A]` "A in first position (and anything after)"
  * `[null, B]` "anything in first position AND B in second position (and anything after)"
  * `[A, B]` "A in first position AND B in second position (and anything after)"
  * `[[A, B], [A, B]]` "(A OR B) in first position AND (A OR B) in second position (and anything after)"
* `fromBlock` if not null, then all events since this block will be fetched and passed to the callback.
* `toBlock` if null, then the event will be listened to until `unlisten` is called. If not null, then the `callback` will stop being called after this block was reached. This parameter is ignored if `fromBlock` is null.
* `callback` a function that will be called with an [EthereumEvent](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumEvent) as its first and only parameter. If this function is asynchronous, then it won't be called again until it resolves. Events will be placed on a queue. Mind you that if your callback never resolves, then you'll lock up the library. _Also, make sure your callback doesn't throw! Handle your Errors!_ 

This function resolved when the search range between `fromBlock` and `toBlock` or between `fromBlock` and the current block is finished.

```js
// No example. (Feel free to suggest one!)
```
***
## Web3Connection.unlisten([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString) address, Array topics, Function callback)

Stops calling the callback

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) Web3Connection.clientVersion()

Returns a string containing whatever the endpoint feels like. Usually its name and version.

```js
const Web3Connection = require("arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
console.log(await web3.clientVersion()); // "Geth/v1.8.14-stable-316fc7ec/linux-amd64/go1.10"
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer)) Web3Connection.keccak256([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer) data)

Hashes the given data. You should probably use the `js-sha3` library... Unless making the endpoint do the work and suffering from the consequences of latency is really what you want.

```js
const Web3Connection = require("arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
console.log((await web3.keccak256(Buffer.from("haha yes"))).toString("hex")); // "ff93c554f2f838caaf4977ac245122da303634f09870b0e430187637232cf782"
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.networkID()

Returns the current network ID. Common values are:
* `1`: Ethereum Mainnet (Or an improperly configured custom network)
* `2`: Morden Testnet (deprecated)
* `3`: Ropsten Testnet
* `4`: Rinkeby Testnet
* `42`: Kovan Testnet

```js
const Web3Connection = require("arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
console.log(await web3.networkID()); // 1
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.networkPeerCount()

Returns number of peers currently connected to the node endpoint.

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.protocolVersion()

Returns number the current ethereum protocol version.

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) || [SyncStatus](https://github.com/ARitz-Cracker/arc-web3/wiki/SyncStatus)) Web3Connection.isSyncing()

If the end point is syncing, it will return [SyncStatus](https://github.com/ARitz-Cracker/arc-web3/wiki/SyncStatus). Otherwise, it will return `false`.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)) Web3Connection.isMining()

Returns true if the node is mining, false if it isn't.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)) Web3Connection.coinbase()

If the connected endpoint is mining, this will return the address all the block payments are going to.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber)([BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)) Web3Connection.gasPrice()

Returns the current gas price. (Actual return value depends on the configuration of the endpoint)

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.blockNumber()

The most recent block number.

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber)) Web3Connection.getBalance([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString) address [,[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber])

Returns the balance of the specified account in wei. Divide the returned value by `1e18` if you want the value in Ether.

Second argument is the block number, which is useful for getting someone's past balance. If no block number is specified, the latest one will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.getTransactionCount([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString) address [,[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber])

Returns the number of transactions _sent_ from the specified address.

Second argument is the block number, which is useful for getting someone's past data. If no block number is specified, the latest one will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.getBlockTransactionCount([[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) blockHash || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber])

Returns the amount of transactions that are in the specified block. This function can accept a block's hash, or its number. If no arguments are given, the latest block will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.getUncleCount([[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) blockHash || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber])

Returns the amount of uncles associated with the specified block. This function can accept a block's hash, or its number. If no arguments are given, the latest block will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer)) Web3Connection.getCode([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString) address)

Returns the EVM byte code at the specified address.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([TransactionHash](https://github.com/ARitz-Cracker/arc-web3/wiki/TransactionHash) Web3Connection.sendRawTransaction([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer) rawSignedTx)

Returns a transaction hash representing the transaction you just sent

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([EthereumBlock](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumBlock)) Web3Connection.getBlock([[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) blockHash || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber])

Returns a bunch of data describing a block in the Ethereum blockchain. This function can accept a block's hash, or its number. If no arguments are given, the latest block will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([EthereumTransaction](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumTransaction)) Web3Connection.getTransaction([TransactionHash](https://github.com/ARitz-Cracker/arc-web3/wiki/TransactionHash) txHash || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber [,[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockIndex])

Returns a bunch of data describing a transaction in the Ethereum blockchain. See the [EthereumTransaction](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumTransaction) page for more info.
* If you're looking up a transaction by its hash, only use the first argument.
* If you're looking up a transaction by its block and index, you may use a blocks hash or number as the first argument, and the numerical index as the second argument.

```js
// No example. (Feel free to suggest one!)
```


***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([EthereumTransactionReceipt](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumTransactionReceipt)) Web3Connection.getTransactionReceipt([TransactionHash](https://github.com/ARitz-Cracker/arc-web3/wiki/TransactionHash) tx)

This function only accepts a transaction hash. See the [EthereumTransactionReceipt](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumTransaction) page for more info.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([EthereumBlock](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumBlock)) Web3Connection.getUncle([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) blockHash || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber, [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) index)

Gets an uncle block. First argument is a block's number or hash. Second argument is a numerical index.

```js
// No example. (Feel free to suggest one!)
```