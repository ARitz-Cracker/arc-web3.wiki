This library includes a `BigNumber` constructor. You should always use this constructor to ensure that any internal checks if a value _is_ a BigNumber succeed.

You can view the [BigNumber.js](http://mikemcl.github.io/bignumber.js) documentation for more information.

In JavaScript, any integers above `9,007,199,254,740,991` or below `-9,007,199,254,740,991` are going to have rounding errors. Since Ethereum and its smart contracts almost entirely rely on 256-bit integers to do anything, (which is wayyyyy beyond JavaScript's integer range) we have to use the [BigNumber.js](http://mikemcl.github.io/bignumber.js) library.

Currently no custom configuration is being done in the BigNumbers returned by any functions in this library. Division won't truncate or anything like it does in Solidity. If any Numbers or BigNumbers with decimals are passed to a function which expects an integer, they'll be rounded down (towards zero).