The CosmonautClient is the main wrapper around the DocumentClient that the SDK exposes.
Ideally you want your CosmonautClient to be a singleton.

It adds several features on top the DocumentClient such as:

* Event Logging with the option for Application Insights logging.
* Automatic retrying when you get those nasty 429s.
* Returning null instead of NotFound exception when a document is not found.
* Async Query methods for Databases/Collections/Documents/Offers/Entities
* SQL querying method with object parameters (like Dapper)

It is used for every operation that the CosmosStore will do.
