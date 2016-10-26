SatisMeter uses REST API to export list of responses in either CSV or JSON format.

* Open API keys in SatisMeter (Settings/ Integrations/ API keys) and note Project ID and Read Key

* Run the following command, replace XXXXX for Project ID and YYYYY for Read Key


**To export responses in JSON format:**

```
curl "https://app.satismeter.com/api/responses?startDate=2015-01-01T00:00:00.000Z&project=XXXXX&page%5Bsize%5D=100&page%5Bnumber%5D=1" -H AuthKey:YYYYY
```
* You can use the page[number] and page[size] query parameters for JSON export

* You should get a list of responses for the requested timeframe (see [sample](https://dl.dropboxusercontent.com/u/2438292/satismeter/api-docs/responses.json)).

**To export responses in CSV format:**

```
curl "https://app.satismeter.com/api/responses?startDate=2015-01-01T00:00:00.000Z&project=XXXXX&format=csv" -H AuthKey:YYYYY
```