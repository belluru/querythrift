# QueryThrift

QueryThrift reviews BigQuery SQL before you run or schedule it. Paste a query,
and Claude points out what makes it expensive or slow, then suggests a rewrite
that returns the same results.

It works from the SQL and schema you share, so it needs no Google Cloud sign-in
and never runs your query.

## What it checks

- Columns and partitions that are read but not needed
- Partition filters that look right but still scan the whole table
- `LIMIT` used in the hope of lowering the cost
- Joins that multiply rows and can make totals wrong
- The same data scanned more than once
- Sorts, distinct counts, and self-joins with cheaper alternatives

Changes that would alter your results are labeled, not made silently.

## Example prompts

- "Review this BigQuery query before I schedule it hourly."
- "Why does this query scan the whole table? It is partitioned by event_date."
- "Make this query cheaper without changing the results."

For the best review, include the table's partition and clustering columns.

## Limits

The review is based on what you paste. It cannot see your real table sizes or
query plan, so check the bytes estimate in BigQuery before relying on a rewrite.

## Privacy

QueryThrift has no connectors, hooks, or scripts, and its author receives no
data. What you paste is handled by Claude like any other message.

## Support

Report problems in [GitHub issues](https://github.com/belluru/querythrift/issues).

QueryThrift is an independent project and is not affiliated with Google.
BigQuery is a trademark of Google LLC.

## License

[MIT](LICENSE)
