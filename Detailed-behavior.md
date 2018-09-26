In a few words, µFunds works by fetching a Morningstar page, parsing the asked data in it and just returning it back to you. More concretely, the performed steps are the following:

1. The user calls the `muFunds` function from a Google Sheets spreadsheet for a certain `option` (asset attribute), `id` (asset identifier) and, optionally, `country` (a country in which the asset is available for sale).

2. If `country` is explicitly given by the user, then µFunds plans to fetch a Morningstar [_snapshot_ page](https://github.com/joseballester/muFunds/wiki/Detailed-behavior#quote-and-snapshot-pages) for the introduced international version. Otherwise, µFunds plans to fetch a Morningstar [_quote_ page](https://github.com/joseballester/muFunds/wiki/Detailed-behavior#quote-and-snapshot-pages), with no associated country. 

    1. If the page is cached by Google Apps Script's cache from the last 2 hours, then no external call is performed.
    2. Otherwise, the page is fetched and saved in Google Apps Script's cache for the next 2 hours.

3. The asked attribute is parsed from the Morningstar page's HTML. After that:

    1. If data is found and seems consistent and reliable, the attribute value is returned as a result of the function call.
 
    2. If the fetched page is a _quote_ page (no defined country) and data is not found, or seems inconsistent or not reliable, then µFunds will try to repeat steps 2-3 by using a _snapshot_ page from the country obtained by:
        1. taking it from the asset identifier, `id`, if this is a ISIN, or
        2. searching it in Google Apps Script's cache, in case some other user has already defined a country for this same asset, or
        3. returning an error and asking the user to explicitly define a country as the third argument of the function call.

    3. If the fetched page is a _snapshot_ page and data is not found, or seems inconsistent or not reliable, then µFunds returns an error saying that the asset is not compatible.

It is important to note that _snapshot_ pages are called by Morningstar IDs, so sometimes an initial step searching for a translation from standard identifiers (e.g. ISIN, ticker) to Morningstar IDs is necessary.

More technical details and the actual code implementation can be found in the [Code section of this repository](https://github.com/joseballester/muFunds).

## _Quote_ and _snapshot_ pages

As explained before, µFunds works by fetching Morningstar pages and parsing their HTML to obtain the asked values (at this moment: NAV, daily change, NAV date, currency, expenses and category). This information is publicly available to humans usually via Morningstar's snapshot pages for each country, but there is also a less user-friendly Morningstar quote page.

* _**Quotes**_ (used by default) happen to be the easiest way to get information from an asset, regardless of the used identifier. Quotes can be fetched via `http://quotes.morningstar.com/fund/c-header?t={id}`, where `{id}` can be replaced by different asset identifiers, such as ISINs, American mutual fund tickers, ETF tickers, Morningstar IDs, etc. 

     * **(+) Advantages:** No country need to be chosen, no translation from standard identifiers to Morningstar IDs is required, and the page size is lower (no ads, no user interface) resulting in lower loading times.

     * **(-) Disadvantages:** Expenses data is usually not available. Sometimes data is provided in a different currency of the asset's, is provided incorrectly or is not provided at all. For this reason, the third optional `country` argument makes sense for this specific cases.

* _**Snapshots**_ (used as backup, or if `country` is explicitly defined by the user) expects to simulate the human behavior when checking for the data manually in a Morningstar website. Snapshots can be fetched via `http://www.morningstar.{country}/{country}/funds/snapshot/snapshot.aspx?id={msid}`, where `{country}` represents a 2-letter country code (general case, but exceptions apply) and `{msid}` represents an asset's Morningstar ID.

     * **(+) Advantages:** All attributes are up-to-date and reliable, including expense ratios, as the information is the one provided directly to Morningstar's visitors.

     * **(-) Disadvantages:** A country where the asset is available for sale has to be chosen, and not always matches with the ISIN's country (e.g. Luxembourg doesn't have a Morningstar website). Standard identifiers such as ISINs or tickers have to be translated to Morningstar IDs. A complete page is loaded, which can lead to higher loading times.