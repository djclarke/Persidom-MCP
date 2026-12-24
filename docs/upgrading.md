# Upgrading a definition

A server definition and the Persidom MCP runtime are versioned separately. The definition names the runtime release
it was built and tested with, and moving it to a newer release is one reviewed change: read the release notes, run
`upgrade`, check the definition with the new runtime, and commit. The precise rules are in
[server definition 3.6.2](../design/server-definition.md#362-which-runtime-a-definition-needs).

Below, `persidom` stands for `java -jar persidom-mcp-server.jar`, the runtime release you run.

## The runtime pin

```yaml
apiVersion: persidom/v1   # the definition's format
runtime: 0.2.0            # the Persidom MCP release this definition was built and tested with
server:
  name: sales
  version: 1.4.0          # the definition's own version
```

`init` writes `runtime:` with its own release. A development build of the runtime (built from a clone) writes none,
since it has no release to pin. What a runtime does with the pin:

| The runtime is | It |
|---|---|
| the pinned release | runs the definition |
| a newer release of the same major version (`0.2.3` for `0.2.0`) | runs it, and logs both versions |
| an older release (`0.1.0` for `0.2.0`, or `0.2.0-rc.1` for `0.2.0`) | refuses, and names the release to use, since the definition may use what it lacks |
| a release of another major version (`1.0.0` for `0.2.0`) | refuses, and points to `upgrade` |
| a development build | runs it, with a warning |
| any release, with no `runtime:` in the definition | runs it as before; `--validate` suggests pinning it |

The pin is a minimum within its major version, so a patch or minor release runs every definition of its major
version. Before 1.0 every release is major version 0. The check applies wherever the runtime reads a definition: when
the server starts, `--validate`, `--test`, `call`, `edit` and `package`. `--validate` and the startup line show it:

```text
  runtime:  Persidom MCP 0.2.3, newer than the definition's pin 0.2.0
```

The pin also drives the rest of the definition's life:

- **The build file** (`repo build-file`, [Your own repository](your-repository.md#4-test-and-package-with-maven))
  fetches the pinned release and checks its checksum, so `mvn verify` tests the definition on the runtime it names.
- **A package** ([Packaging](packaging.md)) records the release it bundles and the pin in `package.json`, and
  `package` warns when they differ: package with the pinned release's JAR.
- **Commits** made with `repo commit` carry the runtime in their `Runtime` trailer.

A runtime older than 0.2.0 does not know `runtime:` and refuses a pinned definition as an unknown property, which is
the same answer: run it with the pinned release or later.

## Moving to a newer release

Get the new runtime first. With the skill, its script downloads a release and checks its checksum:

```sh
JAR=$(PERSIDOM_MCP_VERSION=0.2.0 sh <skill folder>/scripts/persidom-runtime.sh)
```

Then, in the definition's repository, on a new branch:

```sh
persidom repo start --repo . --path mcp/sales --branch persidom/runtime-0.2.0
persidom upgrade --definition mcp/sales --check      # what would change, and the release notes; changes nothing
persidom upgrade --definition mcp/sales
persidom --definition mcp/sales --validate
persidom --definition mcp/sales --test
persidom repo commit --definition mcp/sales --step runtime --include pom.xml \
  --subject "Persidom MCP 0.1.0 to 0.2.0"
```

Run `upgrade` with the release you are moving to. It:

1. refuses to move the definition to an older release than its pin;
2. converts anything the new release no longer reads (`migrate`, for example a definition from 0.1.0-alpha.3 or
   earlier with `queries/`, `reports/` or `writes/` folders), and lists each change;
3. sets `runtime:` in `persidom.yaml`, adding it after `apiVersion:` when the definition has none, and keeps the rest
   of the file as it was;
4. moves the build file's `persidom-mcp.version` to the same release, when `repo build-file` wrote it (at the top of
   the repository, or the file `--build-file` names);
5. prints the release notes to read (the new release, and a comparison of every change since the old one) and the
   commands that check and commit the change.

It needs no database. A runtime that is a development build pins a release only when given `--to <release>`.

Read the release notes before you commit: they say what changed in defaults, settings and tools. `--validate` and
`--test` then show whether the definition still loads and still returns what its tests expect on the new runtime. A
failing test is the point of the exercise: fix the definition, or the test if the change is one you accept, in the
same commit. With a build file, `mvn verify` runs both on the pinned release.

The skill does all of this as its `upgrade` step when you ask it to move a definition to a newer release: it reads the
release notes with you, asks before it changes anything, and commits only a definition that passes.

## From 0.1.0

The design-time skill is now `create-mcp-for-database`; in 0.1.0 it was `configure-server-from-schema`. If you installed it
from the skills download, delete the old folder when you unzip the new one. Your definition needs no change for this.

A definition made with 0.1.0 has no `runtime:`; its build file's `persidom-mcp.version` names 0.1.0. Its format is
unchanged. `upgrade` with the 0.2.0 runtime adds `runtime: 0.2.0` and moves the build file to 0.2.0, so from then on
a 0.1.0 runtime refuses it rather than running it without what it now uses.

From 0.2.0, every tool's description starts with the server's `title`, or its `name` without one. `init` in 0.1.0 wrote
no title, so add one that says what the data is ([the descriptor](building-a-definition.md#the-descriptor)).

0.2.0 is stricter, mostly about security. Some setups that started on 0.1.0 stop with a message until you change them:

| On 0.1.0 | On 0.2.0 |
|---|---|
| HTTP without `transport.http.auth.issuer` started, open to every program on the machine | It doesn't start. Set the issuer and `publicUrl`, or add `--no-auth` to try it on your own machine |
| Without OAuth, the write tools were on | With `--no-auth` they are off, unless you add `--writes definition` |
| `http://` was accepted in `publicUrl`, `issuer` and `jwksUri` | Only for localhost. Use `https://`, or set `allowPlainHttp: true` on a private container network |
| A password inside `connection.url` was accepted | It is refused. Move it to `connection.password` as a [reference](connections-and-monitoring.md) |
| A password encrypted with EclipseLink's own tool was decrypted | It is not. Give the password itself, through a [reference](connections-and-monitoring.md#credentials) |
| A `${file:...}` secret that its group or other users could read was accepted | It is refused, on Linux and macOS. Run `chmod 600` on the file ([Secret file permissions](connections-and-monitoring.md#secret-file-permissions)) |
| The server started with a mapped table or column missing or unreadable, and only calls that used it failed | It doesn't start, and lists each one. Run `--validate` against the database before you deploy |
| `--validate` passed with an account that lacks a right the write tools need | On PostgreSQL it fails, and names each missing right. Use the account the server runs with. To validate with a read-only account, add `--writes none` ([what it checks](getting-started.md#check-that-a-database-fits-the-definition)) |
| An HTTP server whose database was down when it started exited | It starts, isn't ready, and connects when the database is back. Set `connection.startup: fail` to keep the old behaviour ([Starting while the database is down](connections-and-monitoring.md#starting-while-the-database-is-down)) |

Desktop bundles and clients that start the server over stdio need no change for the first three. See
[Remote HTTP with OAuth](remote-http-oauth.md#configuration).

These changes affect programs and agents that call the tools:

- A failed call no longer has `structuredContent`. Its text still starts with the code and message, and its code and details
  are JSON in the second text block ([Errors](reading-data.md#errors)).
- A database outage is now `UNAVAILABLE`. In 0.1.0 it was `DATABASE_ERROR`, or `PERMISSION_DENIED` for a
  database in read-only mode ([Database outages](connections-and-monitoring.md#database-outages)).
- A create tool requires a value for each column the definition marks `NOT NULL`, unless the definition fills it or says
  `required: false` ([Writing an operation](writes-and-locking.md#writing-an-operation)).
- A report column calculated with `COALESCE`, `NULLIF` or `CASE`, such as `COALESCE(SUM(o.total), 0)`, now has the type of
  its parts, so it can be charted. An average in one is a JSON number, and in 0.1.0 it could be text.
- An unknown key in `orderBy`, such as `direction` for `dir`, is refused. In 0.1.0 it was ignored, so rows came back in the
  wrong order. `call` and definition tests also refuse unknown arguments on the built-in read tools, so a test that has one
  fails until you correct it.

Also check these on an existing definition:

- `init` now leaves a repeated table prefix out of entity names, so generating again from a `selection.yaml` can name an
  entity `Customer` that was `CrmCustomer`. The definition you have keeps its names
  ([Table name prefixes](building-a-definition.md#table-name-prefixes)).
- Mark what is `NOT NULL` in the database ([below](#mark-what-every-row-has)).
- Run `edit sensitive` to review columns that may hold passwords, tokens or keys. Only `init` hides them by itself
  ([Sensitive columns](sensitive-columns.md)).
- Over HTTP the server now keeps all `pool.max` connections open, unless you set `min`
  ([Connection pool](connections-and-monitoring.md#connection-pool)).
- A stopping server finishes its running calls, for up to 25 seconds. With Docker, allow 30 seconds to stop
  ([Stopping and restarting](remote-http-oauth.md#stopping-and-restarting)).

### Mark what every row has

From 0.2.0, `init` marks every `NOT NULL` column and foreign key in the mappings, and the server relies on the marks.
`upgrade` doesn't add them to an existing definition:

- **Foreign keys** are not marked in any definition made before 0.2.0. Such a definition works, but reads the related row
  with an outer join where an inner join would do.
- **Other columns** are not marked in a definition first made with a pre-release of 0.1.0. `describe_entity` then tells
  agents `"nullable": true` for a column such as `customer.email` that is never empty, and create tools don't ask for it.

On PostgreSQL, MySQL, MariaDB and H2 this lists the columns, primary keys included. Use your own schema's name:

```sql
SELECT table_name, column_name FROM information_schema.columns
WHERE is_nullable = 'NO' AND table_schema = 'public' ORDER BY table_name, ordinal_position;
```

For each one that is mapped and is not a key or the lock version, name the attribute, or the relationship for a foreign key:

```sh
persidom edit --definition mcp/sales required Customer.email
persidom edit --definition mcp/sales required Order.customer
```

A create tool then requires the attribute. If the database fills the column itself, with a default or a trigger, add
`required: false` to it in the write.

A build file written by 0.1.0 packages only the JAR, and `upgrade` changes only its pin. To build the desktop bundle
(`.mcpb`) on every `mvn package` as well, run `repo build-file` again after upgrading. It rewrites the whole file, so
put back any change you made by hand
([Test and package with Maven](your-repository.md#4-test-and-package-with-maven)).

Tools such as Renovate can open the same change for each new release: a regex manager on the `runtime:` line, with
GitHub Releases as the data source. Whether to use one is your choice; review each change as above.

## Not yet

These are on the [roadmap](../design/roadmap.md#definition-repositories-spec-server-definition-36):

- A CI template that fetches the pinned release and runs `--validate` and `--test` on every pull request (D4, T4).
- A new definition format: there is only `persidom/v1`. A runtime that brings a new one will convert it in
  `upgrade`.
