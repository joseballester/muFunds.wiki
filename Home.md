µFunds is a Google Sheets add-on introducing all type of data for your assets (mainly mutual funds and pension plans) into your spreadsheet: last NAV and its date, currency or expenses ratio, as well as fund category, investment style and other attributes from Morningstar. By the use of a simple spreadsheet formula, the desired data can be introduced into your document for many purposes, e.g. portfolio supervision and management or investment strategies. 

## Compatible assets

µFunds aims to provide relevant information for most of the assets tracked by Morningstar, especially mutual funds and pension plans. Currently, µFunds is compatible with many mutual funds and pension plans from all the continents. Furthermore, sometimes it can accidentally be compatible with ETFs or stocks, but in this case we recommend using the Google Finance function over µFunds.

For complete information about compatible assets, countries and identifiers, check our [Compatibility](https://github.com/joseballester/muFunds/wiki/Compatibility) page.

## How it works

Starting from the `muFunds()` function call, µFunds will fetch a Morningstar quote or snapshot page and load the asked attribute of the asset from it, thanks to a rudimentary but effective tool called HTML parsing. Google Apps Script's cache may be used as an intermediate step to avoid fetching several times the same page within a small period of time.

For detailed information about how µFunds works, including all the use cases, please check the [Detailed behavior](https://github.com/joseballester/muFunds/wiki/Detailed-behavior) page.

## How to install

### Install as a Google Sheets addon (first use)

1. Visit the [µFunds page in the Google Sheets add-on store](https://chrome.google.com/webstore/detail/µfunds/adjnddecjgjonhbloaflpoijndefpndm) and press the Add (**+ Free**) button.

2. A new spreadsheet will open. Give µFunds permissions to work in the spreadsheets where µFunds is called.

3. That's it! You can now try and use µFunds in this spreadsheet and new ones if you activate the add-on.

### Activate in a spreadsheet (following uses)

1. In a new or existing spreadsheet, where you aim to use µFunds, navigate through the menu bar and choose **Add-ons > Manage addons**.

2. A new window will open. For µFunds, click on **Manage** and press **Use in this document**. Now you can use µFunds!

## Privacy

For µFunds developers, privacy is an important matter to care about. Fortunately, µFunds is a really simple Google Sheets addon that performs a single, well-defined task, making it really easy to [explain how your privacy is respected](https://github.com/joseballester/muFunds/wiki/Privacy-policy).