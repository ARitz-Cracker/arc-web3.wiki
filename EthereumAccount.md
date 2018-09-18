`EthereumAccount` is an class representing... Ethereum accounts, funny enough.

Properties:
* ([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString)) `address`: The account's address.

Methods:
* [constructor](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#new-ethereumaccountaddressstring--privatekeybuffer)
* [balance](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#promisebignumber-ethereumaccountbalancenumber)
* [transfer](https://github.com/ARitz-Cracker/arc-web3/wiki/EthereumAccount#promisesubmittedtransaction-ethereumaccounttransferethereumaccount--addressstringbignumber)

***
## new EthereumAccount([AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString) || [PrivateKeyBuffer](https://github.com/ARitz-Cracker/arc-web3/wiki/PrivateKeyBuffer))

EthereumAccounts can be created using an address or private key. If an address is provided, the account will be read-only and you won't be able to transfer funds or use write functions in EthereumContracts.

```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber)) EthereumAccount.balance([[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)])

Returns the accounts balance. You can specify a block number if you wish to look up historical balance. If no arguments are given, it will return the latest balance.
```js
// No example. (Feel free to suggest one!)
```
***
## [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)([SubmittedTransaction](https://github.com/ARitz-Cracker/arc-web3/wiki/SubmittedTransaction)) EthereumAccount.transfer(EthereumAccount || [AddressString](https://github.com/ARitz-Cracker/arc-web3/wiki/AddressString),[BigNumber](https://github.com/ARitz-Cracker/arc-web3/wiki/BigNumber))

Transfers some wei to the specified account.

```js
// No example. (Feel free to suggest one!)
```