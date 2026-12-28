# Testing a definition

`--validate` proves that a definition loads and that every tool resolves against the database. It says nothing
about what a tool returns. Definition tests do: each one calls tools as an agent would and checks the JSON that comes
back, so a model edit, a schema change in the database or a runtime upgrade that changes a result fails a test
instead of reaching an agent. The precise rules are in
[server definition section 3.7](../design/server-definition.md#37-definition-tests-tests).

Tests are plain YAML files in the definition's `tests/` folder, one test per file. Any person or agent can write them;
the format needs no particular tool.

```text
my-server/
├── persidom.yaml
├── model/
└── tests/
    ├── best-selling-rock-artists.yaml
    └── two-editors-one-playlist.yaml
```

## A test

A test has a `description` and one or more `steps`. Each step `call`s a tool with `arguments` and says what it
should `expect`:

```yaml
# tests/best-selling-rock-artists.yaml
description: Best-selling rock artists of 2024 and 2025, by copies sold
steps:
  - call: report_best_selling_artists
    arguments: { fromDate: "2024-01-01T00:00:00", toDate: "2026-01-01T00:00:00", genre: Rock, pageSize: 6 }
    expect:
      count: 6
      fields:
        rows[0].artist: U2
        rows[0].copiesSold: 49
      shape:
        rows[*]: [artistId, artist, copiesSold]
```

A step runs through the same code as an MCP call: argument checks, limits, entity kinds, write conditions and
locking all apply. A step with no `expect` must simply succeed.

## What a step can expect

| Key | Checks |
|---|---|
| `error` | The call fails with this code: `CONFLICT`, `PRECONDITION_FAILED`, `NOT_FOUND`, `INVALID_PARAMETER` and the other codes in [Reading data](reading-data.md) and [Writes](writes-and-locking.md). Without it, any error fails the step |
| `count`, `minCount`, `maxCount` | The number of items: `items` of a query, `rows` of a report, `versions` of `entity_history`, `changes` of `entity_changes`, `entities` of `list_entities`, or 1 for `find_entity`'s `item` |
| `fields` | Values at paths into the result (below) |
| `shape` | The attribute names every object at a path has, and no others |

Every successful step also checks that the result matches the tool's
[output schema](reading-data.md#output-schemas), because clients refuse one that doesn't.

A path is attribute names joined with dots, with `[0]` for one list element or `[*]` for all of them:
`items[0].customer.name`, `rows[*].artist`, `error.details.refresh.tool`. With `[*]`, every element must pass.

A field's expected value is either a value, compared exactly, or one of these checks:

| Check | Passes when |
|---|---|
| `{ in: [OPEN, SHIPPED] }` | The value is one of the list |
| `{ matches: "INV-\\d+" }` | The value matches the regular expression, as a whole |
| `{ present: true }` | There is a value (it may be null) |
| `{ absent: true }` | There is no such attribute |
| `{ count: 2 }`, `{ minCount: 1 }`, `{ maxCount: 10 }` | The value is a list of that size |

Numbers compare by value, so `total: 2.97` matches the decimal string `"2.97"` that results carry
([Reading data](reading-data.md)). Quoting the value (`"2.97"`) works too.

## Using an earlier result

Name a step, and later steps can use its result with `${name.path}`, so a test never hard-codes a version or a key
the database generates:

```yaml
# tests/two-editors-one-playlist.yaml
description: A change made from a stale playlist version is a CONFLICT that says how to re-read
steps:
  - name: read
    call: find_entity
    arguments: { entity: Playlist, id: 18 }
  - name: colleague
    call: update_playlist
    arguments: { id: 18, version: "${read.item.version}", name: On-The-Go 1 (renamed) }
  - call: add_playlist_track
    arguments: { playlistId: 18, trackId: 1, playlistVersion: "${read.item.version}" }
    expect:
      error: CONFLICT
      fields:
        error.details.currentVersion: "${colleague.item.version}"
        error.details.refresh.tool: find_entity
```

A string that is only a reference takes the value as it is, so a number stays a number. A reference inside other text
is replaced by the value's text. References work in `arguments` and in expected values.

## Writes are rolled back

Each test runs in one database transaction that is rolled back when it ends, whether it passes or fails. Write tests
leave no rows, no [row history](history-and-as-of.md) and no [change records](audit.md#change-records), and can run
again and again. Later steps see the earlier steps' writes, so a test can create the order it then reads. A step that
fails (an expected `CONFLICT`, say) is undone on its own, and the test goes on.

With row history on, each step gets its own time, as separate tool calls would: the database's time, or one
millisecond after the previous step's when the transaction's clock has not moved. So a test can change one row
several times (create a playlist, then add tracks to it), and read the versions with `entity_history`, or read `asOf`
the start of an earlier version.

## Read tests and write tests

A test that calls one of the definition's write operations is a **write test**; every other test is a **read test**.
The runner works this out from the tools each test calls, so there are no folders or tags to keep up to date. The
output and the JUnit report show which is which.

Read tests are the common case, and run on the read-only account a server normally uses:

```sh
java -jar persidom-mcp-server.jar --definition my-server --test --writes none
```

`--writes none` runs the read tests and reports every write test as skipped, naming the writes it calls, before it
reaches the database. The server offers no write tools in that run, as when it is served with `--writes none`.

Write tests need an account that may write, even though nothing is kept. Without `--writes none`, a write test whose
account may not make a change (the call answers `PERMISSION_DENIED`, or `UNAVAILABLE` with `reason: read_only`) is also
reported as skipped, with the reason, rather than failed. To skip a test on purpose, give it `skip: <reason>`.

Keys the database generates from a sequence or identity column are used up by rolled-back creates, as by any
rolled-back insert, so a generated id can skip numbers. Assert on keys from earlier steps (`${order.item.id}`), not
on fixed numbers.

## Run the tests

```sh
java -jar persidom-mcp-server.jar --definition my-server --test
java -jar persidom-mcp-server.jar --definition my-server --test two-editors-one-playlist
java -jar persidom-mcp-server.jar --definition my-server --test --test-report target/persidom-tests
java -jar persidom-mcp-server.jar --definition my-server --test --writes none
```

`--test` runs every test in `tests/`, or the ones named (by file name, without `.yaml`), against the database in the
descriptor. It prints pass, fail or skip for each test, with the first failed assertion and the JSON the step
returned, and exits 1 when a test fails:

```text
Running 2 tests of chinook-music-store (1 read, 1 write) from my-server/tests; each is rolled back
  PASS  read  best-selling-rock-artists (95 ms)
  FAIL  write two-editors-one-playlist (16 ms): step 3, add_playlist_track: expected error CONFLICT, but the call succeeded
        it returned:
        { ... }
2 tests: 1 passed, 1 failed, 0 skipped (0.782s)
```

`--test-report <dir>` also writes JUnit XML (`TEST-persidom-<server>.xml`), which CI systems show as test results,
with read and write tests grouped as `persidom.<server>.read` and `persidom.<server>.write`.
A definition with no `tests/` folder has nothing to run, and `--test` exits 0.

Point the tests at a test database, through the descriptor's `${env:...}` settings: rolled back or not, a test runs
real statements, and nothing can tell a production database apart. Test calls are written to the
[audit log](audit.md) like any call, with `"test": true`.

The [build file](your-repository.md#4-test-and-package-with-maven) that `repo build-file` writes runs `--test` in
`mvn verify`, after `--validate`, with the report in `target/persidom-tests/`.

## Tests the skill writes

When you build a definition with the design-time skill, it shows you an example call for each query, report and write
you add. Once you accept the tool, the skill turns that example into a test with `test add`, so you approve the
expected result once, and commits it together with the tool. It tells you in a line what the test checks. To pin a value that
must never change, tell the skill which one. The command works the same by hand:

```sh
java -jar persidom-mcp-server.jar test add --definition my-server \
  --field 'rows[0].artist' report_top_artists '{"pageSize": 3}'
```

```text
Wrote tests/report-top-artists.yaml (passes, rolled back): Artists with the most tracks: the result has the shape agents rely on
  It checks:
  - at least one row, not the example's 3, which changes as rows are added and removed
  - every row has exactly artistId, artist, trackCount: the shape agents rely on, which changes only when the definition does
  - rows[0].artist is "Iron Maiden": pinned (--field) from the example the user accepted
```

The file starts with the same list as comments, so anyone reading the test knows why it asserts what it does:

```yaml
# Written by 'test add' from an example call that was accepted: report_top_artists {"pageSize":3}
# It checks:
# - at least one row, not the example's 3, which changes as rows are added and removed
# - every row has exactly artistId, artist, trackCount: the shape agents rely on, which changes only when the definition does
# - rows[0].artist is "Iron Maiden": pinned (--field) from the example the user accepted
description: "Artists with the most tracks: the result has the shape agents rely on"
steps:
  - call: report_top_artists
    arguments: { pageSize: 3 }
    expect:
      minCount: 1
      shape:
        rows[*]: [artistId, artist, trackCount]
      fields:
        rows[0].artist: Iron Maiden
```

The call runs in a transaction that is rolled back, as a test does. By default a test asserts only what stays true as
the data changes:

| Tool | The test asserts |
|---|---|
| A query or report | At least one item or row, and the attribute names every item or row has (`shape`) |
| `find_entity` | The key asked for, and the item's attribute names |
| A create or update | The values the call set and the values the operation fixes, that a key the database assigns and the new version come back, and how many `items` (such as an invoice's lines) were created |
| A delete | That the row was deleted |
| A write locked through another entity | That the call checked and incremented that entity's version (`locked`) |

Totals, counts and other values that change as rows are added are left out. To keep one, name it with
`--field <path>` (repeatable), and the test expects the value the example returned, which you have already seen; use
`--count` to expect the example's exact number of results. Both suit a test database whose data does not change.

**Writes and their locks.** A test never hard-codes a version: with a version lock, it first reads the row (or the
entity it is locked through) with `find_entity` and sends the version it read, as an agent does. With
[changed-attributes locking](writes-and-locking.md) it sends the values it read in `expected`. A locked write also
gets a second test, `<name>-conflict.yaml`, for the stale case: the `CONFLICT` an agent gets, and the `find_entity`
call the error tells it to make before deciding with the user what to do.

- An update is made twice from the same read: the second is the `CONFLICT`, and learns the current version.
- A create locked through another entity (a track added to a playlist), or a delete, sends the version before the one
  in the example. Versions only grow, so that version stays stale.
- A create with no lock has no stale case, and gets no second test; the command says so.

**When it refuses.** `test add` runs each test before writing it, and writes none that fails. It also refuses an
example that fails (show one that succeeds first), a query or report that returns nothing (it would prove little), a
write that `tools.writes` does not enable yet, and a test file that exists already (use `--name`, or `--replace` to
write it again from a new example, for example after you deliberately change what a tool returns).

| Option | Meaning |
|---|---|
| `--name <test>` | The file name, `tests/<test>.yaml`; by default the tool's name with `-` for `_` |
| `--description <text>` | What the test shows, in your words; by default from the tool's title |
| `--field <path>` | Also expect the example's value at this path (`rows[0].artist`, `item.status`) |
| `--count` | Expect the example's exact number of results instead of at least one |
| `--replace` | Write the test again, over the existing file |

In a [repository](your-repository.md), `repo commit` runs every test after `--validate` and refuses a step whose
tests fail, so a model edit that changes what agents see is caught in the step that makes it. Then either change the
edit, or write the test again with `--replace` if the change is the one you want.

## Not served, not packaged

`tests/` is left out of the [definition fingerprint](audit.md#the-definition-fingerprint) and out of every
[package](packaging.md): tests never change what agents see, and a package carries only what it serves.

## Writing good tests

Assert on what stays true as rows change: the shape of a result, keys and reference data, the presence of an error,
and counts as `minCount` rather than exact totals. Exact numbers suit a fixed test database (as in the samples), rows
the test creates itself, or entities with history read `asOf` a fixed time ([Row history](history-and-as-of.md)).

The samples have tests to copy from: [`samples/chinook/music-store/tests`](../samples/chinook/music-store/tests) (one
or more per [scenario](../samples/chinook/SCENARIOS.md): reports, playlist writes and a `CONFLICT`, invoices, a
duplicate purchase and refused writes), [`samples/chinook/history-tests`](../samples/chinook/history-tests) (row
history and `asOf` reads, added to the definition when history is turned on) and
[`samples/order-desk/tests`](../samples/order-desk/tests) (an order and its lines, shipping, a stale version and a
closed order).

## Not yet

These are on the [roadmap](../design/roadmap.md#definition-tests-spec-server-definition-37):

- A CI template that runs the tests on every pull request (T4).
- The AdventureWorks scenarios as tests (T5; the Chinook ones are done), and fixture data for tests (T6).
- Golden files that keep a whole result, on request.
