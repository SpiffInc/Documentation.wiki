Spiff has four methods for importing your commission data into our app. Here are the methods with more information about each:

- [A direct connection](#direct-connection)
- [A manual import wizard within the Spiff app](#manual-import-wizard)
- [An API endpoint where you can send the manual import spreadsheet](manual-import-api-endpoint)
- [A Webhook API](webhook-api)

## Direct Connection

Currently we only support direct connections to Salesforce, Quickbooks Online, Stripe, and Looker.

Connecting with any of the aforementioned CRMs is simple. All you have to do is log into your Spiff account as an admin and select the [connector you'd like to use from the Connectors page](https://app.spiff.com/connectors). This automatically imports data and each connector has specific configuration options.

## Manual Import Wizard

Within Spiff we've built a method to take any set of data, slice it into different tabs and import it from within Spiff. The manual import wizard takes a spreadsheet in `xlxs` format with some specific requirements. You can read more about those [here](https://stackoverflow.com/c/spiff-com/questions/637)

## Manual Import API Endpoint

If you're using the Excel spreadsheet from the previous option, you can actually automate the process by sending a POST request to `https://app.spiff.com/api/v1/manual_imports` with the spreadsheet as a multipart file called `attachment`

See [this item](https://stackoverflow.com/c/spiff-com/a/703/3) for details on how to authenticate your API request.

## Webhook API

Optionally you can also send data record-by-record to Spiff's webhook API. To get started with this, you let us know which types of records you want to start syncing and we'll give you a specific URL for each. From there you send a PUT request to the URL to insert a record and a DELETE request to remove it. Each request will need to be authenticated. See [this item](https://stackoverflow.com/c/spiff-com/a/703/3) for details on how to authenticate your API request.