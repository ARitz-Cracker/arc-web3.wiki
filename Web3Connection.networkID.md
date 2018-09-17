## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) [Web3Connection](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection).networkID()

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