# Steps 6 and 7. Named queries and reports, and their tests

## Step 6. Named queries: entities with the right amount of the graph

When agents need related data together ("orders with their customer and lines"), add a named query. Write it from the user's question, with its parameters, title and descriptions, and show the tool with one example result; don't ask about its parts. It is JPQL that selects one entity, with an entity graph of the attribute paths to load and return. The graph is both the load plan (to-one targets joined, one batch statement per collection level per page) and the JSON shape. Spec 2.12 has the format; the user guide page is `docs/queries-and-reports.md`.

```sh
java -jar $JAR edit --definition defs/sales add-query Order orderDetails \
  "SELECT o FROM Order o WHERE o.customer.region = :region AND o.status = :status ORDER BY o.orderDate DESC" \
  --description "Orders for one region, with customer and lines." \
  --hint "mcp.title=Order details" --hint "mcp.optional=status" \
  --hint "mcp.param.region=EAST, WEST or NORTH" --hint "mcp.param.status=OPEN, SHIPPED or CANCELLED (default: any)" \
  --graph "orderDate, status, total, customer.name, lines.quantity, lines.product.name"
```

- The query is named `<Entity>.<camelCaseName>`; the tool is `query_` plus the name in snake case (`query_order_details`). Write the JPQL with the model's entity and attribute names, which `describe_entity` shows, not table or column names.
- Parameters are `:name`. Their types come from what they are compared with, so don't declare them. Every parameter is required unless `mcp.optional` lists it; an optional one that isn't passed drops the comparisons that use it.
- `mcp.param.<name>` describes a parameter for agents, `mcp.title` titles the tool, and `--description` is the tool's description.
- Only `SELECT`. No native SQL (`FUNCTION`, `SQL`, `COLUMN`...), no positional parameters (`?1`).

Keep graphs as small as the use case allows. Different use cases get different queries over the same entities. Do not add mappings for them. Every named query is exposed as a tool, so add only the ones agents should call; `edit remove-query Order.orderDetails` takes one out.

**Write its test, without asking.** When the user accepts a query (here), a report (step 7) or a write (step 8f), turn the example call they just saw into a test, with the same tool and arguments:

```sh
java -jar $JAR test add --definition defs/sales query_order_details '{"region":"EAST","pageSize":2}' \
  --description "East orders come with their customer and lines"
```

`test add` makes the call again, rolled back, writes `tests/<name>.yaml` (the tool name with `-` for `_`, or `--name`), runs it, and prints what it checks and why; the file starts with the same list. By default it asserts only what stays true as the data changes: for a query or report, at least one result and the attribute names every result has, never today's totals or counts. Tell the user in one line: "I added a test that East orders come back with these attributes. It doesn't check totals, because those change." Then:

- When the user names a value that should never change, such as the name of a fixed reference row or a key, add `--field <path>` (quote the path: `--field 'rows[0].artist'`) and `--replace`. Use `--count` (the example's exact number) only for a test database whose data does not change. Don't ask for either.
- If it refuses: an example that returns nothing needs arguments that return rows (find them yourself, and show that call instead); an example that fails is not accepted yet.
- Run `java -jar $JAR --definition <dir> --test`, and commit the tool and its test together (step `queries`, `reports` or `writes`), with `Checked: --validate and --test passed` in the body.

If the runtime does not know `test add` (a release before 0.2.0), skip the tests, tell the user they come with a newer runtime, and carry on.

From then on, a later `edit` that changes what a tool returns fails its test (`repo commit` refuses the step). Show the user the failure: either change the edit, or, if they want the new result, write the test again from a fresh example with `test add ... --replace`.

## Step 7. Named reports: flat, aggregated answers

When the question is a total, a count or a list of values across tables ("sales by region"), add a named report: JPQL that selects values, each with an `AS` name that becomes its column. It runs as one SQL statement and returns rows; the tool is `report_<name>`.

```sh
java -jar $JAR edit --definition defs/sales add-query Order salesByRegion \
  "SELECT o.customer.region AS region, COUNT(o.id) AS orderCount, SUM(o.total) AS totalValue FROM Order o WHERE o.orderDate >= :fromDate AND o.orderDate < :toDate GROUP BY o.customer.region ORDER BY totalValue DESC" \
  --description "Order count and value per customer region for a date range." \
  --hint "mcp.title=Sales by region" \
  --hint "mcp.param.fromDate=Start of the range, inclusive" --hint "mcp.param.toDate=End of the range, exclusive"
```

Paths such as `o.customer.region` are inner joins; use `LEFT JOIN o.customer c` to keep rows with no customer. Many databases keep dates in `TIMESTAMP` columns (`local-date-time` in `describe_entity`), so a date range over one takes `2025-01-01T00:00:00`; the tool's description shows agents an example. Clients that support MCP Apps open a report as a chart. When the label or number column it would pick is wrong (a first name rather than a last name), add `--hint "mcp.chart=bar x=lastName y=totalSales"` (`bar`, `line`, `pie` or `none`). Decimals come back as strings and dates as ISO-8601, by a fixed contract with no options (spec 4.2.1). Explain that only when the user wonders about it, and don't offer to change it.

`edit add-query` validates each query against the database; if it fails, nothing changes and the message names the query and the problem (an unknown path, a parameter hint for a parameter the query doesn't use, a missing `AS`). Validate, and show the output once, with realistic parameters:

```sh
java -jar $JAR --definition defs/sales --validate
java -jar $JAR call --definition defs/sales report_sales_by_region '{"fromDate":"2026-07-01","toDate":"2026-10-01"}'
java -jar $JAR call --definition defs/sales query_order_details '{"region":"EAST","pageSize":2}'
```

When the user accepts the report, write its test ("Write its test" in step 6).

A definition made for an earlier release, with `queries/`, `reports/` or `writes/` folders, doesn't start; `java -jar $JAR migrate --definition <dir>` converts it once (`upgrade`, step 10, runs it for you).
