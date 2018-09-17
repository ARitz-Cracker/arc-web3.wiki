# Promise(Buffer) Web3Connection.keccak256(Buffer)

Hashes the given data. You should probably use the `js-sha3` library... Unless making the endpoint do the work and suffering from the consequences of latency is really what you want.

```js
const Web3Connection = require("./arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
console.log((await web3.keccak256(Buffer.from("haha yes"))).toString("hex")); // "ff93c554f2f838caaf4977ac245122da303634f09870b0e430187637232cf782"
```