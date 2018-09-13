This is the bridge between your plebeian centralized computer and the Godly Ethereum network. (Node not included)

Right now only HTTP and HTTPS is supported. But WebSocket support will come soon!

```js
const Web3Connection = require("./arc-web3").Web3Connection;
const web3 = new Web3Connection("http://192.168.5.5:8545");
```