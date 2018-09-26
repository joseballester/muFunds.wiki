For µFunds developers, privacy is an important matter to care about. Fortunately, µFunds is a really simple Google Sheets addon that performs a single, well-defined task, making it really easy to explain how your privacy is respected.

For specific details of how µFunds works, including where your introduced data can be sent or saved, please refer to the [Detailed behavior](https://github.com/joseballester/muFunds/wiki/Detailed-behavior) page or, if you're a developer, directly to the [Code section of this repository](https://github.com/joseballester/muFunds).

As a consequence of its simple behavior, µFunds does not save your data anywhere, apart from Google Apps Script's cache. In this last case, Morningstar fetches are saved for 2 hours and the relationships between asset identifiers and countries are saved indefinitely. 

Only Google and Morningstar can get anonymous information as a result of a µFunds function call, probably only for statistics purposes. For more information, please refer to their privacy policies [here](https://privacy.google.com) and [here](https://www.morningstar.com/about/privacy-policy.html).