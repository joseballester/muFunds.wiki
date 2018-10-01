This page aims to include all countries and asset types that are compatible with µFunds, and to list what asset identifiers are compatible for every situation.

## About asset identifiers

* **ISIN** or International Securities Identification Number. The ISIN is a 12-character alphanumeric code used for unique identification of a security, as a result of normalizing its assigned national identifier. Its first two characters represent the issuing country, followed by nine alpha-numeric characters (the National Securities Identifying Number or NSIN) and one numerical check digit.

    Most securities (equities, debt, entitlements, derivatives...) are identified by a ISIN, which makes a standard asset identifier and the most used for identifying assets in µFunds.

* **Morningstar ID** (non-official name). Apart from standard codes that identify certain assets, in most countries Morningstar uses an internal code to identify each tracked asset, which we will call _Morningstar ID_. This information can be really useful for certain assets that cannot be found in Morningstar by any other code (e.g. pension plans).

    In this case, you can obtain this ID by searching an asset in Morningstar (preferably European versions) and extracting it as the `id` query parameter of the asset's page URL. For example, the Morningstar ID for the [Vanguard Total Stock ETF (American ETF)](http://www.morningstar.co.uk/uk/etf/snapshot/snapshot.aspx?id=0P00002DAJ) is `0P00002DAJ`, or for the [azValor Global Value PP (Spanish pension plan)](http://tools.morningstar.es/0sgtldtyat/snapshot/snapshot.aspx?SecurityToken=F00000XL5T]2]0]FOESP$$PEN) is `F00000XL5T`.

* **Country or market ticker**. Certain assets can be identified through a ticker in their market. However, Morningstar does not use prefixes for different markets, resulting in ticker coincidences between markets. Therefore, identifying assets via another identifier (ISIN or Morningstar ID) is preferable, although tickers will probably work for most American mutual funds. For stocks or ETFs, consider [using the Google Finance function](https://github.com/joseballester/muFunds/wiki/Compatibility#etfs-stocks-and-other-real-time-data-assets) instead of µFunds.

* **APIR**. The APIR code is universal across the Australian wealth management industry, being used by all the distribution platforms, custodians and fund administrators. Australian mutual funds have certain peculiarities that make them not compatible with Morningstar's quote pages, and must be searched by their APIR in snapshot pages.

## Compatible assets

### ETFs, stocks and other real-time data assets
As µFunds returns data for most of the assets tracked by Morningstar, it can be accidentally compatible with assets such as stocks, Exchange Traded Funds (ETFs) or others with data values that are updated more than once daily. Of course, µFunds will return any data given by Morningstar, but in this case we recommend using the [Google Finance function included in Google Sheets](https://support.google.com/docs/answer/3093281). This last option returns more reliable values that are updated with smaller delays (around 15-30 minutes).

### List of countries, assets and identifiers

| Country | Asset type | Compatible identifiers | Compatible modes |
| ------------- | ------------- | ------------- | ------------- |
| Australia | Mutual funds | APIR | Snapshot only (3)  |
| Austria | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Belgium | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Denmark | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Finland | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| France | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Germany | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Hong Kong | Mutual funds | ISIN, Morningstar ID | Quote only |
| Hong Kong | ETFs (2) | ISIN, Morningstar ID, SEHK Stock Code | Quote only |
| Iceland | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Ireland | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Italy | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Luxembourg | Mutual funds | ISIN, Morningstar ID | Quote and snapshot (1) |
| Norway | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Netherlands | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| New Zealand | Mutual funds | APIR | Snapshot only (3) |
| Portugal | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Singapore | Mutual funds | ISIN, Morningstar ID | Quote only |
| Singapore | ETFs (2) | ISIN, Morningstar ID, SGX Stock Code | Quote only |
| Singapore | Insurance Linked Funds | Morningstar ID | Quote only |
| South Africa | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Spain | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Spain | Pension plans | Morningstar ID | Quote only |
| Spain | ETFs (2) | ISIN, Morningstar ID, BME Ticker | Quote and snapshot |
| Switzerland | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| United Kingdom | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| United States | Mutual funds (4) | ISIN, Ticker, CUSIP | Quote only |

(1) This country does not have its own Morningstar international version. Therefore, snapshot pages should be loaded for a country in which the asset is available for sale, but not the asset's country itself.

(2) For ETFs, stocks and other real-time NAV assets, using Google Finance is preferred over µFunds.

(3) For mutual funds in Australia and New Zealand: `nav` represents the last Exit Price, `change` represents weekly change, and `expenses` present last ICR (Indirect Costs Ratio) data.

(4) Remember that the Google Finance function is compatible with American mutual funds, so it can be a more attractive option in certain cases.

## Snapshot country codes
Currently, µFunds can only parse [_snapshot_ pages](https://github.com/joseballester/muFunds/wiki/Detailed-behavior#quote-and-snapshot-pages) from the following countries. Please take that into consideration when using the `country` parameter in the `muFunds` function.

| Country | Code | Base URL |
| --- | --- | --- |
| Australia | `au` | `http://www.morningstar.com.au` |
| Austria | `at` | `http://www.morningstar.at/at` |
| Belgium | `be` | `http://www.morningstar.be/be` |
| Denmark | `dk` | `http://www.morningstar.dk/dk` |
| Finland | `fi` | `http://www.morningstar.fi/fi` |
| France | `fr` | `http://www.morningstar.fr/fr` |
| Germany | `de` | `http://www.morningstar.de/de` |
| Iceland | `is` | `http://www.morningstar.is/is` |
| Ireland | `ie` | `http://www.morningstarfunds.ie/ie` |
| Italy | `it` | `http://www.morningstar.it/it` |
| Norway | `no` | `http://www.morningstar.no/no` |
| Netherlands | `nl` | `http://www.morningstar.nl/nl` |
| Portugal | `pt` | `http://www.morningstar.pt/pt` |
| South Africa | `za` | `http://www.morningstar.co.za/za` |
| Spain | `es` | `http://www.morningstar.es/es` |
| Switzerland | `ch` | `http://www.morningstar.ch/ch` |
| United Kingdom | `uk` / `gb` | `http://www.morningstar.co.uk/uk` |