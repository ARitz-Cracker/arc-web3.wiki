## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) [Web3Connection](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection).clientVersion()

Returns a string containing whatever the endpoint feels like. Usually its name and version.

```js
const Web3Connection = require("arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
console.log(await web3.clientVersion()); // "Geth/v1.8.14-stable-316fc7ec/linux-amd64/go1.10"
```