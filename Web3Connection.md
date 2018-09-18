This is the bridge between your plebeian centralized computer and the Godly Ethereum network. (Node not included)

Right now only HTTP and HTTPS is supported. But WebSocket support will come soon!

```js
const Web3Connection = require("arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
```

Methods:
* [Promise(String) clientVersion()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisestring-web3connectionclientversion)
* [Promise(Buffer) keccak256(Buffer)](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisebuffer-web3connectionkeccak256buffer)
* [Promise(Number) networkID()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectionnetworkid)
* [Promise(Number) networkPeerCount()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectionnetworkpeercount)
* [Promise(Number) protocolVersion()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectionprotocolversion)
* [Promise(Boolean || SyncStatus) isSyncing()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseboolean--syncstatus-web3connectionissyncing)
* [Promise(Boolean) isMining()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseboolean-web3connectionismining)
* [Promise(AddressString) coinbase()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseaddressstring-web3connectioncoinbase)
* [Promise(BigNumber) gasPrice()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisebignumber-web3connectiongasprice)
* [Promise(Number) blockNumber()](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectionblocknumber)
* [Promise(Number) getTransactionCount(AddressString[,Number])](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectiongettransactioncountaddressstringnumber)
* [Promise(Number) getBlockTransactionCount([String || Number])](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectiongetblocktransactioncountstring--number)
* [Promise(Number) getUncleCount([String || Number])](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisenumber-web3connectiongetunclecountstring--number)
* [Promise(Buffer) getCode(AddressString)](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisebuffer-web3connectiongetcodeaddressstring)
* [Promise(String) sendRawTransaction(Buffer)](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promisestring-web3connectionsendrawtransactionbuffer)
* [Promise(EthereumBlock) getBlock([String || Number])](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseethereumblock-web3connectiongetblockstring--number)
* [Promise(EthereumTransaction) getTransaction(String || Number[,Number])](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseethereumtransaction-web3connectiongettransactionstring--numbernumber)
* [Promise(EthereumTransactionReceipt) getTransactionReceipt(String)](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseethereumtransactionreceipt-web3connectiongettransactionreceiptstring)
* [Promise(EthereumBlock) getUncle(String || Number,Number)](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection#promiseethereumblock-web3connectiongetunclestring--numbernumber)


***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) Web3Connection.clientVersion()

Returns a string containing whatever the endpoint feels like. Usually its name and version.

```js
const Web3Connection = require("arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
console.log(await web3.clientVersion()); // "Geth/v1.8.14-stable-316fc7ec/linux-amd64/go1.10"
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer)) Web3Connection.keccak256([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer))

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
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber)) Web3Connection.getBalance([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)[,[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns the balance of the specified account in wei. Divide the returned value by `1e18` if you want the value in Ether.

Second argument is the block number, which is useful for getting someone's past balance. If no block number is specified, the latest one will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.getTransactionCount([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)[,[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns the number of transactions _sent_ from the specified address.

Second argument is the block number, which is useful for getting someone's past balance. If no block number is specified, the latest one will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.getBlockTransactionCount([[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns the amount of transactions that are in the specified block. This function can accept a block's hash, or its number. If no arguments are given, the latest block will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Web3Connection.getUncleCount([[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns the amount of uncles associated with the specified block. This function can accept a block's hash, or its number. If no arguments are given, the latest block will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer)) Web3Connection.getCode([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString))

Returns the EVM byte code at the specified address.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) Web3Connection.sendRawTransaction([Buffer](https://github.com/ARitz-Cracker/arc-web3/wiki/Buffer))

Returns a transaction hash representing the transaction you just sent

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([EthereumBlock](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumBlock)) Web3Connection.getBlock([[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns a bunch of data describing a block in the Ethereum blockchain. This function can accept a block's hash, or its number. If no arguments are given, the latest block will be used.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([EthereumTransaction](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumTransaction)) Web3Connection.getTransaction([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)[,[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns a bunch of data describing a transaction in the Ethereum blockchain. See the [EthereumTransaction](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumTransaction) page for more info.
* If you're looking up a transaction by its hash, only use the first argument.
* If you're looking up a transaction by its block and index, you may use a blocks hash or number as the first argument, and the numerical index as the second argument.

```js
// No example. (Feel free to suggest one!)
```


***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([EthereumTransactionReceipt](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumTransactionReceipt)) Web3Connection.getTransactionReceipt([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))

This function only accepts a transaction hash. See the [EthereumTransactionReceipt](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumTransaction) page for more info.

```js
// No example. (Feel free to suggest one!)
```

***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([EthereumBlock](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumBlock)) Web3Connection.getUncle([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) || [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number),[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))

Gets an uncle block. First argument is a block's number or hash. Second argument is a numerical index.

```js
// No example. (Feel free to suggest one!)
```