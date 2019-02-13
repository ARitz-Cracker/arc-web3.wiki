`EthereumAccount` is an class representing... Ethereum accounts, funny enough.

Properties:
* ([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)) `address`: The account's address.

Methods:
* [constructor](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#new-ethereumaccountaddressstring)
* [balance](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#promisebignumber-ethereumaccountbalancenumber)
* [setSenderFor](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#ethereumaccountsetsenderforethereumcontract)
* [setSignerFor](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#ethereumaccountsetsignerforethereumcontract)

***
## new EthereumAccount([Web3Connection](https://github.com/ARitz-Cracker/arc-web3/wiki/Web3Connection), [AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString))

EthereumAccounts only act as an abstraction to check an account balance in a more object-oriented way.

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber)) EthereumAccount.balance([[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) blockNumber])

Returns the accounts balance in wei. If you want the ether value, divide by `1e18`. You can specify a block number if you wish to look up historical balance. If no arguments are given, it will return the latest balance.
```js
// No example. (Feel free to suggest one!)
```
***
## EthereumAccount.setSenderFor([EthereumContract](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumContract))

Any future calls to the specified contract will set the `msg.sender` value to this EthereumAccount by default.
```js
// No example. (Feel free to suggest one!)
```
***
## EthereumAccount.setSignerFor([EthereumContract](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumContract))

Alias of the above function. You can't actually use this to sign transactions. Attempting to call a writable function after setting an EthereumAccount as the signer will throw an error. If you want to call writable functions, then you should use an [EthereumAccountSignable](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccountSignable).
```js
// No example. (Feel free to suggest one!)
```