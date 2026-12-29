# Reading data

Every server offers the same read tools over its model. Agents use them to learn the model, look up a row, and
search with filters. This page shows what each tool takes and returns, and the conventions all tools share. The
precise contract is in [server definition 4.2 and 4.3](../design/server-definition.md#4-mcp-surface).

Reads are always on. They return only what the model maps and what the server's database account can read.

## The read tools

| Tool | Use it to |
|---|---|
| `list_entities` | See every entity with its description, key and relationships |
| `describe_entity` | Get one entity's attributes, types, relationships, [kind](entity-kinds.md), lock, [key generation](building-a-definition.md#keys-on-create) and JSON Schema |
| `find_entity` | Read one row by key, with related entities if asked |
| `query_entities` | Search one entity with filters, sorting and paging |
| `entity_history` | Read every version of a row. Offered only when an entity keeps [row history](history-and-as-of.md) |
| `entity_changes` | See which rows were created, updated or deleted in a period. Offered like `entity_history` |
| `query_<name>`, `report_<name>` | Use-case tools the definition adds ([Named queries and reports](queries-and-reports.md)) |

A definition can switch any built-in tool off in its descriptor, and the named queries and reports as a group.
For example, to keep agents to the use cases you designed:

```yaml
tools:
  query_entities: false   # list_entities, describe_entity, find_entity, reports and queries stay on
```

### `describe_entity`

Each attribute shows its type, an example value, whether it is part of the key, and whether it is `nullable`. An
attribute whose column is `NOT NULL` (mapped `nullable="false"`, which `init` writes) has `"nullable": false`, and
the entity's `jsonSchema` lists it under `required` with the key attributes, so an agent knows every row has a value
for it. For example, a customer whose name and region columns are `NOT NULL`:

```json
"jsonSchema": { "type": "object", "properties": { ... }, "required": ["id", "name", "region"] }
```

### `find_entity`

```json
{ "entity": "Order", "id": 1042, "select": ["id", "orderDate", "total", "customer.name"] }
```

- `id` is the key value, or an object for a composite key: `{ "playlistId": 1, "trackId": 3402 }`.
- `select` lists the attributes and relationship paths to return. Without it you get every attribute, with to-one
  relationships nested to `depth` (default 1, at most `limits.maxDepth`).
- `refresh: true` reads the row and everything returned with it from the database, bypassing any cache. Only
  [reference](entity-kinds.md) entities are cached, so it changes nothing for the others, but agents should always
  pass it when re-reading after a [write conflict](writes-and-locking.md#when-a-write-conflicts).
- `asOf` reads the row as it was at a time, when the entity keeps [row history](history-and-as-of.md).

The result is `{ "entity": "Order", "item": { ... } }`, or the error `NOT_FOUND`.

### `query_entities`

```json
{ "entity": "Order",
  "filter": { "and": [
      { "path": "status", "op": "eq", "value": "OPEN" },
      { "path": "customer.region", "op": "in", "value": ["EAST", "WEST"] },
      { "path": "total", "op": "gt", "value": "10000" } ] },
  "select": ["id", "orderDate", "total", "customer.name"],
  "orderBy": [{ "by": "orderDate", "dir": "desc" }],
  "pageSize": 50,
  "count": true }
```

The result is `{ "entity": "Order", "items": [ ... ], "nextCursor": "...", "count": 132 }`. `count` is returned
only when you ask for it, because it costs a second query.

Each `orderBy` entry has `by`, an attribute path, and optionally `dir`, `asc` (the default) or `desc`. An argument or key
that the tool doesn't have is refused, not ignored, so a misspelled sort or filter never gives an answer that only looks
right. The [`call`](building-a-definition.md#see-what-agents-get-call) command and [definition tests](testing-a-definition.md) refuse the same ones.

Without `select`, items hold the entity's basic attributes and the keys of its to-one relationships. With `select`,
related data is loaded for the whole page at once: to-one targets, such as an order's customer, in the same statement,
and each collection, such as its lines with their products, in one more. A row without a target or without lines is
still returned, with no value or an empty list. The server works this out from the mapping, so an agent only names the
attributes it wants. A `select` that comes back to an entity it already shows, such as an invoice line, its invoice and
that invoice's lines again, can cost more statements.

## Filters

Filters are the same in `query_entities` and write conditions (named queries and reports use JPQL instead). A filter is a leaf
`{ "path", "op", "value" }`, or `and`, `or` and `not` nodes over other filters.

| Operator | Meaning | Value |
|---|---|---|
| `eq`, `ne` | equal, not equal | one value |
| `lt`, `le`, `gt`, `ge` | less or greater than (or equal) | one value |
| `between` | inclusive range | `[low, high]` |
| `in`, `notIn` | in a list, not in a list | a list |
| `like` | SQL `LIKE`, with `%` and `_` | a pattern |
| `isNull`, `isNotNull` | null test | none |

A [masked](sensitive-columns.md#what-agents-can-do-with-them) attribute takes only `isNull` and `isNotNull`, and a hidden one
is unknown to every read tool.

Paths follow mapped relationships: `customer.region`, `lines.product.category`. Values are always bound as
parameters and converted to the column's type by the server. Agents never write SQL.

## Paging

Every tool that returns a list takes `pageSize` (default `limits.defaultPageSize`, at most `limits.maxPageSize`) and
`cursor`. A result has `nextCursor` only when more rows exist. To get the next page, pass it back as `cursor` with
the same other arguments.

## Numbers, dates, times and UUIDs

Every server uses one fixed format for values. There are no options to change it.

| Column | JSON | Example |
|---|---|---|
| `DECIMAL`, `NUMERIC` | **string**, as stored, never rounded | `"1234.50"` |
| `REAL`, `FLOAT`, `DOUBLE` | number | `0.25` |
| integers | number | `1042` |
| `DATE` | ISO-8601 date | `"2026-11-23"` |
| `TIMESTAMP` | ISO-8601, **no zone** | `"2026-11-23T08:44:00"` |
| `TIMESTAMP WITH TIME ZONE` | ISO-8601 with the **stored offset** | `"2026-11-23T08:44:00-05:00"` |
| `UUID` | string, 36 characters, lower case | `"0b8f2c1e-5d3a-4f6b-9c7e-2a1d8e4f6b90"` |
| binary | base64 string | |

- Decimals are strings so no client turns them into a binary double and loses digits. Inputs accept a string or
  a number. A report's `columns` mark them `"type": "string", "format": "decimal"`, and charts use them as numbers.
- Times always show seconds. Zones are never invented or converted: a `TIMESTAMP` without a zone means whatever
  the database means by it, and `describe_entity` says so.
- A UUID in a filter or a key may use either case. It must be the whole value: `like` does not apply to it.
- An input in another format, such as `"23/11/2026"`, is refused with an example of the right one.

The full table is in [spec 4.2.1](../design/server-definition.md#421-numbers-dates-times-and-uuids).

## Output schemas

Every tool declares an `outputSchema`, so a client knows what a call returns before making it.
This is what lets a [Code Mode](code-mode.md) client write a program that calls the tools. Reports list their
columns, named queries the shape of their graph, and write tools the item they return. `find_entity` and
`query_entities` return what you select, so their schema leaves the attributes open and `describe_entity` lists them.
Any attribute but a key may be `null`. The rules are in
[spec 4.2.2](../design/server-definition.md#422-output-schemas).

## Errors

A failed call is a tool result with `isError: true` and text that tells the agent what to do, starting with a code:

```text
UNKNOWN_ATTRIBUTE: 'totl': Order has no attribute 'totl'
```

A second text block repeats the code as JSON for programs, with `details` when there are any:
`{"error":{"code":"UNKNOWN_ATTRIBUTE"}}`. An error has no `structuredContent`, which always matches the tool's output
schema.

| Code | Meaning |
|---|---|
| `UNKNOWN_ENTITY`, `UNKNOWN_ATTRIBUTE` | A name that isn't in the model |
| `INVALID_FILTER`, `INVALID_PARAMETER` | A filter, value or argument that doesn't fit |
| `NOT_FOUND` | No row with that key |
| `LIMIT_EXCEEDED` | The result is over `limits.maxResultBytes`, or the call would [read too much](running-the-jvm.md#calls-that-read-far-more-than-they-return) to build it. The message says what to ask for instead |
| `TIMEOUT` | Over `limits.queryTimeoutSeconds` |
| `BUSY` | Every database connection stayed in use. Wait a few seconds and retry once ([Connections](connections-and-monitoring.md#busy)) |
| `UNAVAILABLE` | The database is down or doesn't answer. The call isn't at fault: tell the user, and retry at most once, after `details.retryAfterSeconds` ([Database outages](connections-and-monitoring.md#database-outages)). With `reason: log_stalled`, the server can't write its [audit log](audit.md#when-nothing-reads-the-log) |
| `DATABASE_ERROR` | The database refused the query. The message never carries SQL or credentials. `details.requestId` finds the call in the [audit log](audit.md) |

Write tools add their own codes ([Writes](writes-and-locking.md#errors)).

## Resources

The server also describes its model as MCP resources, for clients that read them. Resources describe structure
only. Data is always reached through tools.

| URI | Content |
|---|---|
| `persidom://model` | An overview of entities, relationships, queries and reports (Markdown) |
| `persidom://entity/{name}` | One entity's description and JSON Schema |
| `persidom://report/{name}` | One report's description, parameters and columns |
| `persidom://query/{name}` | One named query's description, parameters and graph |
| `ui://persidom/results` | The page that shows results as a table or chart ([Interactive results](interactive-results.md)) |

## What agents are told

When an agent connects, the server sends instructions: the descriptor's own `server.instructions`, then a
generated summary of the entities, the queries and reports, and the rules to follow (use paging, prefer reports for
totals, and, when writes are on, how locking works). Every tool is annotated read-only or destructive, so clients
can ask the user before a change. Every tool's description starts with the server's title, so agents also know which
database a tool reads when several servers are connected.
