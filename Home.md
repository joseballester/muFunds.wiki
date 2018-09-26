## About µFunds

µFunds is a Google Sheets add-on introducing all type of data for your assets (mainly mutual funds and pension plans) into your spreadsheet: last NAV and its date, currency or expenses ratio, as well as fund category, investment style and other attributes from Morningstar. By the use of a simple spreadsheet formula, the desired data can be introduced into your document for many purposes, e.g. portfolio supervision and management or investment strategies. 

Once installed, µFunds is ready to use: after introducing the data attribute and the asset identifier, the information will appear in the selected cell. The compatible assets are mutual funds and pension plans from many countries, that can be identified by their ISIN (European funds), ticker (American funds) and also by their Morningstar Security ID (all funds and many pension plans).

## How it works

Starting from the `muFunds()` function call, µFunds will fetch a Morningstar quote or snapshot page and load the asked attribute of the asset from it, thanks to a rudimentary but effective tool called HTML parsing. Google Apps Script's cache may be used as an intermediate step to avoid fetching several times the same page within a small period of time.

No other intermediate steps are executed, and µFunds does not save your data anywhere. Only Morningstar can get anonymous information as a result of the quote or snapshot page being loaded, probably only for statistics purposes. As a consequence, our privacy policy is really simple, including how µFunds works, and is available [here](https://github.com/joseballester/muFunds/wiki/Privacy-policy).