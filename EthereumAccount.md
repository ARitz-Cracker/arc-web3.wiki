`EthereumAccount` is an class representing... Ethereum accounts, funny enough.

Properties:
* ([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)) `address`: The account's address.

Methods:
* [constructor](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#new-ethereumaccountaddressstring)
* [balance](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#promisebignumber-ethereumaccountbalancenumber)

***
## new EthereumAccount([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString) || [PrivateKeyBuffer](https://github.com/ARitz-Cracker/arc-web3/wiki/PrivateKeyBuffer))

EthereumAccounts only act as an abstraction to check an account balance in a more object-oriented way. If you want to send wei or write to contracts, you must use the 

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber)) EthereumAccount.balance([[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns the accounts balance. You can specify a block number if you wish to look up historical balance. If no arguments are given, it will return the latest balance.
```js
// No example. (Feel free to suggest one!)
```
