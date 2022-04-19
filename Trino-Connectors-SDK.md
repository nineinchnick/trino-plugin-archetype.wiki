Should this be only about connectors or any kind of plugins?

There are two major themes when working on connectors:
1. “impedance mismatch” - mapping fields and data types both ways, for reading and for predicate pushdowns
2. accessing the APIs - things like auth, deserializing, rate limits - sometimes there’ll be a java sdk available, in other cases some users might be familiar with using java http clients like okhttp or retrofit; worst case is we have to recommend something

Current efforts:
* docs: https://trino.io/docs/current/develop/spi-overview.html and https://trino.io/docs/current/develop/connectors.html
* example HTTP connector: https://trino.io/docs/current/develop/example-http.html
* trino plugin maven archetype: https://github.com/nineinchnick/trino-plugin-archetype/

Unrefined (some already covered in https://trino.io/docs/current/develop.html):

* basics: SPI overview, connectors (should mention InMemoryRecordSet), example http connector; maybe describe the relationship between the Trino query, splits, nodes, how the recordset must pick columns but can leave row filtering and ordering to the engine
* testing: integration tests from the beginning - query runner for debugging, grab properties from env vars (mention the Config class this early?)
* logging of requests - how to configure the logger and switch to DEBUG level only for the connector
* data mapping: is the data model of the data source easy to translate to tables? are there any composite data types used, like arrays or structs for nested data? should they be normalized into separate tables?
* encoding data in the recordset - strings to slices, timestamps to long, pack higher precision, arrays into blocks, etc but make it complete!
* error handling: which http codes should be ignored (e.g. return empty sets for 404); how to choose the error code when throwing a TrinoException; always produce actionable errors!
* JSON APIs - how to deserialize to objects for further processing; timestamps - avoid legacy Java apis; how to extract error messages; should undeclared fields cause errors
* configuration - needed for: base/endpoint URLs, auth (tokens); describe: defining the Config class, using it with DI, data types, defaults, constraints (min/max, custom validators), sensitive settings, ${ENV:NAME} (requires DI!)
* using Airlift's http client for easier (proxy) configuration
* http apis features:
  * pagination - needs either predicate pushdown to fetch a finite number of pages or limit pushdown; topN pushdown uses ordering, which should either match default order or be pushed down; if number of pages is known, can be parallelized by generating splits for pages
  * order - pushed down as topN, because topN requires order to be defined, but N can be unbounded
  * rate limits - retries with backoff seems out of scope
  * caching - out of scope? rely on http client or materialized views
* describe how pushdowns which happen in the Metadata should add extra info to table and column handles passed later via the split manager to the recordset provider
* predicate pushdown:
  * describe how predicates from the query are converted into domains and how they can be compacted
  * not all SQL predicates will be supported by the endpoint - but some can be normalized into more generic ones and the sql engine will filter extra rows; throw actionable errors for others
  * to support multiple predicates for the same column, dynamic filtering must be implemented, e.g. if only a single ID or status can be specified in a request, make multiple requests by creating multiple splits, each with a subset of predicates
  * predicates can be used instead of config values; since they're provided at query time, no need to create multiple catalogs with same connector just to have different configs; if a required predicate is missing, throw an actionable error
  * (required) predicates can (should) populate some columns in results, if they're not included in the response (e.g. filter by status but there's no status field in response object)
* joins require the following, without it data has to be copied to other connectors, like memory, using CTAS:
  * predicate pushdown to filter one table by values from another
  * dynamic filtering to handle multiple predicates
  * table statistics, to know which side of the join is greater - but these can be hardcoded estimates if some tables are always supposed to contain more rows (1:n relations, like orders to order items)
* using iterators in InMemoryRecordSet allows to stop fetching data if query is cancelled - useful when trying to fetch all pages and predicates turn out to be very wide
* UDF - functions returning array of rows could be used when parameters are required but predicate pushdowns are not implemented yet, downsides - require writing to blocks
