**This class won't be available unless the `arc-web3-signable-accounts` addon is installed!**

**Before using this class, `InitializeWeb3` must be called! See the following example:**
```js
{EthereumAccountSignable, InitializeWeb3} = require("arc-web3");
await InitializeWeb3(); // The EthereumAccountSignable constructor will throw an error until this resolves
let account = new EthereumAccountSignable(...);
```
`EthereumAccountSignable` is an class representing... Ethereum accounts which can sign transactions, funny enough.

Properties:
* ([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)) `address`: The account's address.
* ([PrivateKeyBuffer](https://github.com/ARitz-Cracker/arc-web3/wiki/PrivateKeyBuffer)) `privKey`: The private key used to create this object
* (Uint8Array) `pubKey`: The public key associated with the private key

Methods:
* [constructor](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccountSignable#new-ethereumaccountaddressstring)
* [balance](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccountSignable#promisebignumber-ethereumaccountbalancenumber)
* [setSenderFor](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccountSignable#ethereumaccountsignablesetsenderforethereumcontract)
* [setSignerFor](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccountSignable#ethereumaccountsignablesetsignerforethereumcontract)
* [transfer](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccountSignable#promisetransactionhash-ethereumaccountsignabletransferaddressstring--ethereumcontract--ethereumaccount--ethereumaccountsignable-to-bignumber-amount-number-gasprice-number-gaslimit-number-nonce)

***
## new EthereumAccountSignable([Web3Connection](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection), [PrivateKeyBuffer](https://github.com/ARitz-Cracker/arc-web3/wiki/PrivateKeyBuffer))

EthereumAccounts only act as an abstraction to check an account balance in a more object-oriented way.

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber)) EthereumAccountSignable.balance([[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber])

Returns the accounts balance in wei. If you want the ether value, divide by `1e18`. You can specify a block number if you wish to look up historical balance. If no arguments are given, it will return the latest balance.
```js
// No example. (Feel free to suggest one!)
```
***
## EthereumAccountSignable.setSenderFor([EthereumContract](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumContract))

Any future calls to the specified contract will set the `msg.sender` value to this EthereumAccount by default. The contract's writable functions will also use this EthereumAccountSignable to sign outgoing transactions.
```js
// No example. (Feel free to suggest one!)
```
***
## EthereumAccountSignable.setSignerFor([EthereumContract](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumContract))

Alias of the above function.
```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([TransactionHash](https://github.com/ARitz-Cracker/arc-web3/wiki/TransactionHash)) EthereumAccountSignable.transfer([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString) || [EthereumContract](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumContract) || [EthereumAccount](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount) || [EthereumAccountSignable](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccountSignable) to, [BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber) amount, [Number gasPrice, Number gasLimit, Number nonce])

Sends the specified amount of wei to the specified account. If `gasPrice`, `gasLimit`, or `nonce` aren't sent, they'll be automatically determined.
```js
// No example. (Feel free to suggest one!)
```