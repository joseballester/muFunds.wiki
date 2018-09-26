In a few words, µFunds works by fetching a Morningstar page, parsing the asked data in it and just returning it back to you. More concretely, the performed steps are the following:

1. The user calls the `muFunds` function from a Google Sheets spreadsheet for a certain `option` (asset attribute), `id` (asset identifier) and, optionally, `country` (a country in which the asset is available for sale).

2. If `country` is explicitly given by the user, then µFunds plans to fetch a Morningstar _snapshot_ page for the introduced international version. Otherwise, µFunds plans to fetch a Morningstar _quote_ page, with no associated country.

    1. If the page is cached by Google Apps Script's cache from the last 2 hours, then no external call is performed.
    2. Otherwise, the page is fetched and saved in Google Apps Script's cache for the next 2 hours.

3. The asked attribute is parsed from the Morningstar page's HTML. After that:

    1. If data is found and seems consistent and reliable, the attribute value is returned as a result of the function call.
 
    2. If the fetched page is a _quote_ page (no defined country) and data is not found, or seems inconsistent or not reliable, then µFunds will try to repeat steps 2-3 by using a _snapshot_ page from the country obtained by:

        1. taking it from the asset identifier, `id`, if this is a ISIN, or

        2. searching it in Google Apps Script's cache, in case some other user has already defined a country for this same asset, or

        3. returning an error and asking the user to explicitly define a country as the third argument of the function call.

    3. If the fetched page is a _snapshot_ page and data is not found, or seems inconsistent or not reliable, then µFunds returns an error saying that the asset is not compatible.

More technical details and the actual code implementation can be found in the [Code section of this repository](https://github.com/joseballester/muFunds).