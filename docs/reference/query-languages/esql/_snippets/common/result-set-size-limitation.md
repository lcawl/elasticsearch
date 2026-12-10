For instance,
```esql
FROM index | WHERE field = "value"
```
is equivalent to:
```esql
FROM index | WHERE field = "value" | LIMIT 1000
```

A query with no `LIMIT` uses the current default result size. The example above shows that default. A query with `LIMIT` is capped at the current maximum, and a lower `LIMIT` is left as written.

To overcome this limitation:

* Reduce the result set size by modifying the query to only return relevant data. Use [`WHERE`](/reference/query-languages/esql/commands/where.md) to select a smaller subset of the data.
* Shift any post-query processing to the query itself. You can use the {{esql}} [`STATS`](/reference/query-languages/esql/commands/stats-by.md) command to aggregate data in the query.

The upper limit only applies to the number of rows that are output by the query, not to the number of documents it processes: the query runs on the full data set.

Consider the following two queries:
```esql
FROM index | WHERE field0 == "value" | LIMIT 20000
```
and
```esql
FROM index | STATS AVG(field1) BY field2 | LIMIT 20000
```

In both cases, the filtering by `field0` in the first query or the grouping by `field2` in the second is applied over all the documents present in the `index`, irrespective of their number or indexes size. However, both queries return at most the current maximum, even if more rows were available.

::::{applies-switch}
:::{applies-item} serverless: ga
{{serverless-full}} uses the same default and maximum limits. You can't change these cluster settings:

* `esql.query.result_truncation_default_size`
* `esql.query.result_truncation_max_size`
* `esql.query.timeseries_result_truncation_default_size`
* `esql.query.timeseries_result_truncation_max_size`

Time-series queries that use the [`TS`](/reference/query-languages/esql/commands/ts.md) or [`PROMQL`](/reference/query-languages/esql/commands/promql.md) source commands, including requests to the [{{promql}} HTTP API](/reference/query-languages/promql/promql-http-api.md), use the time-series settings.
:::
:::{applies-item} stack: ga
The current default is [`esql.query.result_truncation_default_size`](/reference/elasticsearch/configuration-reference/esql-settings.md#esql-query-result-truncation-default-size). The current maximum is [`esql.query.result_truncation_max_size`](/reference/elasticsearch/configuration-reference/esql-settings.md#esql-query-result-truncation-max-size).

For time-series queries that use the [`TS`](/reference/query-languages/esql/commands/ts.md) or [`PROMQL`](/reference/query-languages/esql/commands/promql.md) source commands (including requests to the [{{promql}} HTTP API](/reference/query-languages/promql/promql-http-api.md)), the current default is [`esql.query.timeseries_result_truncation_default_size`](/reference/elasticsearch/configuration-reference/esql-settings.md#esql-query-timeseries-result-truncation-default-size) and the current maximum is [`esql.query.timeseries_result_truncation_max_size`](/reference/elasticsearch/configuration-reference/esql-settings.md#esql-query-timeseries-result-truncation-max-size).
:::
::::

A larger result set uses more memory, takes longer to process, and can increase internode traffic within and across clusters.

These limitations are similar to those enforced by the [search API for pagination](/reference/elasticsearch/rest-apis/paginate-search-results.md).

The {{esql}} column shows the current defaults.

| Functionality                                               | Search                  | {{esql}}                                             |
|-------------------------------------------------------------|-------------------------|------------------------------------------------------|
| Results returned by default                                 | 10                      | 1,000                                                |
| Results returned by default (time-series aggregations)      | 10                      | 10,000                                               |
| Default upper limit                                         | 10,000                  | 10,000                                               |
| Default upper limit (time-series aggregations)              | 10,000                  | 10,000,000                                           |
| Specify number of results                                   | `size`                  | `LIMIT`                                              |
| Change default number of results                            | n/a                     | `esql.query.result_truncation_default_size`          |
| Change default number of results (time-series aggregations) | n/a                     | `esql.query.timeseries_result_truncation_default_size` |
| Change default upper limit                                  | index-max-result-window | `esql.query.result_truncation_max_size`              |
| Change default upper limit (time-series aggregations)       | index-max-result-window | `esql.query.timeseries_result_truncation_max_size`   |
