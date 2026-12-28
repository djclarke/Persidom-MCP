# Row history and as-of reads

Row history keeps every version of a row that agents change, in a history table in the same database. With it,
agents and auditors can read data as it was at any moment (`asOf`), see what changed over a period (`entity_changes`),
and see the versions of one row (`entity_history`). The precise rules are in [server definition 2.10](../design/server-definition.md#210-change-history-and-change-records),
and the [Chinook sample](../samples/chinook/README.md) walks through turning it on.

History is off until you turn it on for an entity. The design-time skill recommends it for every
[writable](entity-kinds.md) entity, together with [change records](audit.md#change-records).

## How it works

For each entity with history, a table such as `audit.track_hist` holds the entity's mapped columns plus two times:

| Column | Meaning |
|---|---|
| `row_start` | When this version became current |
| `row_end` | When it was replaced or deleted. Empty for the current version |

EclipseLink's `HistoryPolicy` writes it. An update closes the open version and inserts the new one with the same
time, and a delete closes it. Both happen in the write's own transaction, so a rolled-back change leaves no history.
The times come from the database's clock, so several server instances agree on the order of changes.

Everything one call writes gets **one time**: an order and its lines begin at the same moment, and an old version ends
exactly when the new one begins. On PostgreSQL the time is read when the first history row is written, after any wait for
another caller's lock, so it is close to the commit. It is not the commit itself, which no database can write into
the rows it is committing: for the short time between the two, an `asOf` read of that moment still gives the old version.

Row history records changes made **through this server**. If other applications also write the table, a complete
history needs the database's own mechanism, such as triggers or temporal tables.

## Turning it on

The server's account has no rights to create tables, so turning history on is one step for the DBA and one for the
definition.

**1. Ask for history.** Run `edit history` for each entity:

```sh
java -jar persidom-mcp-server.jar edit --definition defs/store history Track audit.track_hist
```

Without a table name, the default is `<TABLE>_HIST` beside the entity's table. While the table is missing, the edit
changes nothing and prints the statements the DBA must run: the `CREATE TABLE`, a first version of every existing
row (so the first change keeps the values from before), and the grants. H2 and PostgreSQL syntax are supported.

**2. The DBA runs the statements.** Then run the same `edit history` again, and it goes through.

**3. Check.** `--validate` lists the history tables on its `history:` line. The server also checks every history table
and column each time it starts.

An entity locked through a parent (an order line through its order) needs history on the parent too, so an order
and its lines can be read as of the same time. `edit history Track none` turns history off again.

## What agents get

Once any entity keeps history, the server adds two tools and a parameter. `list_entities` and `describe_entity` mark
each entity that keeps history with `"history": true`, and the server's instructions name them, so an agent knows
where it can ask about the past.

| Question | How an agent asks |
|---|---|
| How did things look at a time? | `asOf` on `find_entity` and `query_entities` |
| What changed in a period? | `entity_changes` |
| Which versions of this row were there, ever or in a period? | `entity_history` |

### `entity_history`

Every version of one row, oldest first:

```json
{ "entity": "Customer", "id": 1,
  "versions": [
    { "rowStart": "2026-12-10T19:38:07.730351Z", "rowEnd": "2026-12-10T19:38:34.704711Z",
      "item": { "id": 1, "city": "São José dos Campos", "version": 1, "supportRep": { "id": 3 } } },
    { "rowStart": "2026-12-10T19:38:34.704711Z", "rowEnd": null,
      "item": { "id": 1, "city": "Laval", "version": 2, "supportRep": { "id": 3 } } } ] }
```

Items have `find_entity`'s shape and value formats. `rowEnd` is null for the current version, and set on the last
version of a deleted row. Who made each change isn't returned: that is in the change records, for auditors.

Add `from`, `to` or both for a period. The answer is then every version that was current at some time in it: the one
current at `from`, and those that began after it, up to and including `to`.

### `entity_changes`

What happened to an entity's rows in a period, oldest change first:

```json
{ "entity": "Track", "from": "2026-12-10T00:00:00Z", "to": "2026-12-11T00:00:00Z" }
```

```json
{ "entity": "Track",
  "changes": [
    { "change": "updated", "at": "2026-12-10T19:38:32.118204Z", "id": 1,
      "changed": { "unitPrice": { "old": "0.99", "new": "1.29" }, "version": { "old": 1, "new": 2 } } },
    { "change": "created", "at": "2026-12-10T19:41:07.530118Z", "id": 3504,
      "item": { "id": 3504, "name": "Night Drive", "unitPrice": "0.99", "version": 1, "...": "..." } } ] }
```

- An update lists only the attributes that changed. A create has the new row, and a delete the row as it last was, so
  this is also how to find deleted rows.
- The changes are the difference between reading `asOf` the two times. `from` itself is left out and `to` is included,
  so periods that follow each other never repeat a change. Without `to`, the period runs until now.
- Rows that were there when history was turned on show as `created` at that time.
- It is offered together with `query_entities`, since it reads many rows. Results are paged, and times need an offset.
- On a large history table, an index on `row_start` and one on `row_end` keep it fast.

### `asOf` on `find_entity` and `query_entities`

```json
{ "entity": "Track", "id": 1, "select": ["name", "unitPrice", "album.title"], "asOf": "2026-12-10T14:30:00Z" }
```

- The time is ISO-8601 with an offset (`Z` or `-05:00`). A time without an offset is refused as ambiguous.
- Related entities the read loads are read as of the same time.
- Every entity the read reaches through `select`, `filter` or `orderBy` must keep history, because one without it
  can only be read as it is now. Other to-one relationships are shown as their key.
- A row that didn't exist at that time, or before history was turned on, is `NOT_FOUND`.
- `count` counts as of the same time.
- The parameter's description names the entities that keep history, so agents know where it works.

To see related data as it was at one version, pass that version's `rowStart` as `asOf` to `find_entity`.

## Confidential attributes

History keeps every mapped attribute, including those marked `confidential` with
[`edit audit`](audit.md#what-an-audit-line-may-show). History is evidence of what a row was, so whoever reads it
(auditors, `entity_history`, `asOf` reads) is expected to apply the data protection policies that govern that data.
`confidential` still keeps values out of audit lines and change records. An attribute that agents see
[hidden or masked](sensitive-columns.md) is hidden or masked in `entity_history`, `entity_changes` and `asOf` reads too. A change that a mask hides is not listed. See the decision,
[S13b](../design/decisions.md#s13b-row-history-keeps-every-attribute).

## Protecting the history

History tables should belong to a role other than the server's account. The account needs only `SELECT` and
`INSERT` on them, plus `UPDATE` of `row_end` alone, which closing a version needs (a column grant on PostgreSQL). It
never needs `DELETE`. Startup, `--validate` and `edit` warn when the account could alter the trail. The Chinook
sample also adds a trigger that refuses changes to a closed version.

Retention and erasure requests (GDPR Art. 17, for example) must cover history tables too. The table owner's role
does that outside the server, which never deletes history.

## What it costs

In the Chinook sample on PostgreSQL 16, an `update_track` call goes from one statement to five in one transaction,
and the median time goes from 2.9 ms to 3.8 ms. Reads don't change unless they ask for `asOf`. Storage starts with one
version of every existing row, then grows by one row per change. The sample's
[impacts table](../samples/chinook/README.md#what-changes) has the details.

## Not built yet

- `asOf` on named queries and reports.
- History of entities with inheritance or mapped to several tables.
