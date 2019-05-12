# API Documentation

## Currency
1. **Retrieve All Currency Exchange Rates**<br>
http://52.87.206.237:8000/currencies/<br>
It will return all currency exchange rate information in our server. Currently, we offer only TRY/USD and USD/TRY.
2. **Retrieve Only One Currency Exchange Rate**<br>
http://52.87.206.237:8000/currencies/id <br>
It will return the currency exchange rate according to the given id. ID of USD/TRY is 0, ID of TRY/USD is 1.
3. **Conversion Between Currencies**<br>
http://52.87.206.237:8000/currencies/convert/from/to/amount <br>
It will convert to given amount of money (<amount>) from one currency (<from>) to other currency (<to>). For example, in order to convert 10 TRY to USD;<br>
http://52.87.206.237:8000/currencies/convert/TRY/USD/10