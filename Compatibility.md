This page aims to include all countries and asset types that are compatible with µFunds, and to list what asset identifiers are compatible for every situation.

## About asset identifiers

* ISIN
* Morningstar ID
* American fund ticker

## Verified compatibility list

| Country | Asset type | Compatible identifiers | Compatible modes |
| ------------- | ------------- | ------------- | ------------- |
| Spain | Mutual funds | ISIN, Morningstar ID | Quote and snapshot  |
| Spain | Pension plans | Morningstar ID | Quote |

## Snapshot country codes
Currently, µFunds can only parse [_snapshot_ pages](https://github.com/joseballester/muFunds/wiki/Detailed-behavior#quote-and-snapshot-pages) from the following countries. Please take that into consideration when using the `country` parameter in the `muFunds` function.

| Country | Code | Base URL |
| --- | --- | --- |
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