This page aims to consider, comment and solve errors that µFunds users can face in execution time.

1. **Error: You have selected an invalid option.**

    Please check that you introduced a valid option (check them at [How to use µFunds](https://github.com/joseballester/muFunds/wiki#how-to-use)) as the first argument of the `muFunds` function.


2. **Error: Asset identifier is empty.**

    Please check that you introduced an asset identifier, that should be a string, as the second argument of the `muFunds` function.

3. **Error: Asset country is not compatible.**

    If you have explicitly defined a country as a third argument of the `muFunds` function, try to avoid introducing it or try to use a [compatible 2-letter country code](https://github.com/joseballester/muFunds/wiki/Compatibility#snapshot-country-codes) where the asset is available for sale.

    If you have not explicitly defined a country as a third argument of the `muFunds` function, try to use a [compatible 2-letter country code](https://github.com/joseballester/muFunds/wiki/Compatibility#snapshot-country-codes) where the asset is available for sale.