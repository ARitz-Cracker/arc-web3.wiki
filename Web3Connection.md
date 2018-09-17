This is the bridge between your plebeian centralized computer and the Godly Ethereum network. (Node not included)

Right now only HTTP and HTTPS is supported. But WebSocket support will come soon!

```js
const Web3Connection = require("arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
```

Methods:
* TODO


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
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) || [SyncStatus](https://github.com/ARitz-Cracker/arc-web3/wiki/Type-%22SyncStatus%22)) Web3Connection.isSyncing()

If the end point is syncing, it will return [SyncStatus](https://github.com/ARitz-Cracker/arc-web3/wiki/Type-%22SyncStatus%22). Otherwise, it will return `false`.

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) || [SyncStatus](https://github.com/ARitz-Cracker/arc-web3/wiki/SyncStatus)) Web3Connection.coinbase()

If the end point is syncing, it will return [SyncStatus](https://github.com/ARitz-Cracker/arc-web3/wiki/Type-%22SyncStatus%22). Otherwise, it will return `false`.

```js
// No example. (Feel free to suggest one!)
```
