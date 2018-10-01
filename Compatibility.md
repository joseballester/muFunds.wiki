This page aims to include all countries and asset types that are compatible with µFunds, and to list what asset identifiers are compatible for every situation.

## About asset identifiers

* ISIN
* Morningstar ID
* American fund ticker

## Compatible assets

### ETFs, stocks and other real-time data assets
As µFunds returns data for most of the assets tracked by Morningstar, it can be accidentally compatible with assets such as stocks, Exchange Traded Funds (ETFs) or others with data values that are updated more than once daily. Of course, µFunds will return any data given by Morningstar, but in this case we recommend using the [Google Finance function included in Google Sheets](https://support.google.com/docs/answer/3093281). This last option returns updated more reliable values with smaller delays (15-30 minutes).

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
| Spain | ETFs (2) | ISIN, Morningstar ID, Ticker | Quote and snapshot |
| Switzerland | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| United Kingdom | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| United States | Mutual funds | Ticker | Quote only |

(1) This country does not have its own Morningstar international version. Therefore, snapshot pages should be loaded for a country in which the asset is available for sale, but not the asset's country itself.

(2) For ETFs, stocks and other real-time NAV assets, using Google Finance is preferred over µFunds.

(3) For mutual funds in Australia and New Zealand: `nav` represents the last Exit Price, `change` represents weekly change, and `expenses` present last ICR (Indirect Costs Ratio) data.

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