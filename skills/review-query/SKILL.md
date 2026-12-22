---
name: review-query
description: "Reviews BigQuery SQL for cost and speed problems and suggests a rewrite that returns the same results. Use when the user shares a BigQuery query, or a query with its table schema, and asks to review it, make it cheaper or faster, explain why it scans so much data, or check it before scheduling it."
---

# Review a BigQuery query

Find what makes the query expensive or slow, explain it briefly, and offer a
rewrite that returns the same results. Work from the SQL and schema the user
gives you. No Google Cloud access is needed.

## Gather what matters

Look for these facts in what the user already shared:

- the partition column and its type, and the clustering columns in order
- rough table sizes, and which join keys are unique
- how often the query runs, and whether billing is on-demand or by slots

If some are missing, review anyway and state each assumption. Ask at most one
question, and only when the answer would change the main recommendation. Never
invent a schema, table size, or cost.

## Check the query

Check in this order, because bytes read usually matter most.

### Bytes read

- **Unused columns.** Storage is columnar, so `SELECT *` reads every column.
  Name the needed columns. An outer `SELECT *` over a subquery that already
  names its columns is not a problem.
- **No partition filter.** On a partitioned table, look for a filter on the
  partition column.
- **A filter that cannot prune.** Pruning needs the partition column compared
  with a value known before the scan starts. Comparing it with a subquery result
  or another table's column can read every partition. Wrapping it in a function
  such as `FORMAT_DATE` or `CAST` to a string can too. `DATE(ts)` on a table
  partitioned by day on the timestamp `ts` normally still prunes, so do not
  report it as a certain problem.
- **Clustering not used.** Filters help most when they include the first
  clustering column. Comparing a clustered column inside a function can prevent
  block pruning.
- **`LIMIT` used to save money.** On a table that is not clustered, `LIMIT` does
  not reduce the bytes billed.
- **Repeated scans.** A `WITH` clause referenced several times can be evaluated
  each time. Suggest a temporary table or one combined aggregation.

### Work done after the read

- **Exploding joins.** Check whether both sides can have several rows per key.
  This can also make sums and counts wrong, so report it as a possible
  correctness problem. Suggest aggregating before the join.
- **Late filters.** Filter and aggregate before joining where the result stays
  the same.
- **A `LEFT JOIN` undone by `WHERE`.** A `WHERE` filter on the right-hand table
  drops unmatched rows. Ask which behavior is intended instead of changing it.
- **`DISTINCT` hiding duplicates.** Find where the duplicates come from.
- **A global `ORDER BY` without `LIMIT`.** The final sort can run on one worker.
- **Exact distinct counts.** `APPROX_COUNT_DISTINCT` is cheaper but changes the
  result, so offer it only as an option.
- **Latest row per key by self-join.** A window function with `QUALIFY` often
  needs only one scan. Point out how ties are handled.

### Table design

Suggest partitioning, clustering, or a materialized view only when the query
runs often or the user asks. Say that partitioning an existing table means
creating a new one.

## Keep the results the same

The rewrite must return the same rows and columns unless you clearly label a
change. Watch `NULL` handling, time zones, date boundaries, ties, duplicates, and
output column names. If you replace `SELECT *` without knowing which columns are
needed, use a clearly marked placeholder list.

Never add a date filter silently. If the original reads all history, offer the
filter as an option, because it changes the result.

## Write the answer

1. **Verdict:** one sentence with the biggest problem, or that the query is
   already in good shape.
2. **Findings:** a short list, most important first. Give each the part of the
   query, why it costs more, and the fix. Mark each as **certain** or **depends
   on** a named assumption.
3. **Rewrite:** the full query in a SQL block. Leave this out if nothing needs
   to change.
4. **What changed in the results:** "Nothing", or each difference.
5. **How to check:** compare the bytes estimate shown in the BigQuery query
   editor before running each version. For clustered tables the estimate is an
   upper limit, so compare bytes billed after a run.

If the query is already good, say so and stop. Do not pad the list with style
opinions. Do not promise a percentage or an amount of money unless the user gave
the numbers behind it, and show the calculation when you do.
