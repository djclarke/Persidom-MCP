# Choosing a database to design against

Building a definition needs a database your machine can reach. It doesn't need production. Design against a
**non-production database with the same structure as production**, then
[move the finished definition](#moving-to-production) by giving it production's address and account.

| You have | Design against |
|---|---|
| A test or staging database with production's tables that your machine can reach | That database: the best choice |
| One in the cloud | The same, once your machine can [reach it](#databases-in-the-cloud), or a [clone or branch](#clones-and-branches) of it |
| None you can reach, and the source is PostgreSQL | A [structure-only copy](#a-structure-only-copy-in-a-local-postgresql) in a local PostgreSQL, made from a file someone with access gives you |
| None you can reach, and the source is another database | Ask its administrator for a test copy. The recipe below works only from PostgreSQL to PostgreSQL |

Avoid designing against production. Sample calls and row counts put load on it, and the rows they return reach your
coding agent. Persidom MCP can't tell a production database from any other, so it won't stop you. If there is no
other way, use a read-only account limited to the tables you need, and a quiet time.

## What each step needs

The *structure* is the tables, columns, keys and comments. Most of the work needs nothing else:

| Step | Needs rows? | On a copy with no rows |
|---|:-:|---|
| `init` | No | Writes the same definition as from the full database, apart from the connection's URL |
| Other `edit` changes, `--validate` | No | Work as usual |
| `relationships`, `edit required` | Yes | Run, but say that [empty tables](building-a-definition.md#empty-tables) prove nothing: `relationships` reports *size unknown*, and `edit required` warns that nothing was checked. Ask someone who knows the data |
| `call` | Yes | Runs, and returns no items, so you don't see what an agent would get |
| `test add`, `--test` | Yes | `test add` refuses an example that returns nothing, and tests that expect rows fail |

A few [made-up rows](#add-a-few-made-up-rows) are enough for `call` and the tests. They still say nothing about how
large a collection is in production, although `relationships` then counts them and calls it small.

## What your coding agent sees

A coding agent that runs these commands reads their output, and so does the provider of its model. That output is the
structure, the row counts from `relationships`, and **the rows that `call` prints**. An accepted
[test](testing-a-definition.md#tests-the-skill-writes) also keeps the arguments of its example call, and any value you
pinned, in your git repository.

So use a database whose rows you may share: made-up rows, or real ones with personal and confidential values masked.
A copy of production holds production's data, even when it is called "test".

## A structure-only copy in a local PostgreSQL

This gives you a private database with production's tables and no data. You need PostgreSQL's client tools and either
a local PostgreSQL or Docker.

### 1. Export the structure

Someone who can reach the source database runs this once and sends you the file. The account needs `SELECT` on the
tables, although no rows are read:

```sh
pg_dump --schema-only --no-owner --no-privileges \
  -h db.example.com -U their_account -d sales -f sales-structure.sql
```

- `--no-owner` and `--no-privileges` leave out the source's accounts, which don't exist on your machine.
- For part of a large database, choose whole schemas with `--schema=sales`. Choosing tables with `--table` leaves out
  the tables their foreign keys point to, and the file then fails to load.
- `pg_dump` must be at least as new as the source server.
- Read the file before you pass it on. It has no rows, but it includes comments, views and function code.

### 2. Load it

Start a PostgreSQL that only your machine can reach, of the same major version as the source:

```sh
docker run -d --name sales-design -p 127.0.0.1:5432:5432 -e POSTGRES_PASSWORD=postgres postgres:17
export PGHOST=localhost PGUSER=postgres PGPASSWORD=postgres
```

On Linux, the later [test of a hosted server in Docker](your-repository.md#5-host-it-and-try-it-in-docker) can't reach a
port published on `127.0.0.1` alone. Publish it on the Docker bridge's address as well, usually
`-p 172.17.0.1:5432:5432`.

With a PostgreSQL that is already installed, set those variables for its administrator instead. Then load the file and
create the account you will design with:

```sh
createdb sales_design
psql -v ON_ERROR_STOP=1 -d sales_design -f sales-structure.sql
psql -v ON_ERROR_STOP=1 -d sales_design <<'SQL'
CREATE ROLE mcp_reader LOGIN PASSWORD 'reader';
GRANT USAGE ON SCHEMA public TO mcp_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO mcp_reader;
SQL
```

Repeat the two `GRANT` lines for each schema you use. If `psql` stops at `\restrict`, it is older than the `pg_dump`
that wrote the file: update your PostgreSQL client. If it stops at `CREATE EXTENSION`, your PostgreSQL doesn't have an
extension the source uses: install it, or remove that line if none of your tables need it.

Then generate the definition as usual, with `jdbc:postgresql://localhost:5432/sales_design` as the URL
([`init`](building-a-definition.md#generate-a-starter-definition-init)).

### Add a few made-up rows

Two or three rows per table show you the JSON agents get, and let you write tests. Your coding agent can write the
`INSERT` statements from the structure. Insert parents before their children:

```sql
INSERT INTO customer (customer_id, first_name, last_name, email) VALUES (1, 'Test', 'Customer', 'test@example.com');
INSERT INTO invoice (invoice_id, customer_id, invoice_date, total) VALUES (1, 1, '2026-01-15', 1.98);
```

Load them as the administrator, since `mcp_reader` can only read. Keep this file and the structure file in your
repository, outside the definition folder: anyone, and a CI job, can then rebuild the database your tests expect.

## Databases in the cloud

A managed PostgreSQL is still PostgreSQL, so the commands are the same. What differs is getting to it. The facts below
come from the providers' documentation (checked December 2026). We tested the TLS and timeout settings against a local
PostgreSQL, but nothing on this page against a cloud provider.

### Reaching a private address

A cloud database usually has an address that only its private network can reach. Use your organization's VPN, or a
tunnel:

- **AWS:** [Session Manager port forwarding](https://aws.amazon.com/blogs/database/securely-connect-to-amazon-rds-for-postgresql-with-aws-session-manager-and-iam-authentication)
  through an instance in the same network, with the document `AWS-StartPortForwardingSessionToRemoteHost`.
- **Google Cloud:** the [Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/postgres/sql-proxy) handles sign-in
  and encryption, but not the route: for a private address it must run where that network can be reached.
- **Anywhere:** SSH through a bastion host, `ssh -L 5432:<database host>:5432 <bastion>`.

### TLS and tunnels

Some providers refuse connections without TLS; Amazon RDS does by default from PostgreSQL 15. Check the server's
certificate too: download the provider's CA certificates
([Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)) and name the file in the
URL:

```text
jdbc:postgresql://<database host>:5432/sales?sslmode=verify-full&sslrootcert=/path/to/ca.pem
```

`verify-full` also checks the host name, so it fails through a tunnel when the URL says `localhost` (*The hostname
localhost could not be verified*). Keep the real host name in the URL, and point that name at your own machine while
the tunnel is open, with a line in `/etc/hosts`:

```text
127.0.0.1   <database host>
```

Remove the line afterwards. If you can't edit that file, `sslmode=verify-ca` with `localhost` checks the certificate
but not which server it belongs to. The Cloud SQL Auth Proxy encrypts the connection itself, so connect to it on
`localhost` without these settings.

### Short-lived sign-in tokens

Cloud databases can accept a token from the provider's sign-in in place of a password. Export it in the variable that
`--password-env` names:

```sh
# Amazon RDS and Aurora: a new connection must start within 15 minutes
export DB_PW="$(aws rds generate-db-auth-token --hostname <database host> --port 5432 --region <region> --username <user>)"

# Azure Database for PostgreSQL, with Microsoft Entra: valid for 5 to 60 minutes
export DB_PW="$(az account get-access-token --resource-type oss-rdbms --query accessToken -o tsv)"
```

Use the database's own host name and port for the token, even through a tunnel. Every command opens a new connection,
so an expired token fails with an authentication error. Create a new one and run the command again.

A coding agent usually keeps the environment it was started with, so a token you export later doesn't reach it. Put
the token command in a small script of your own, for example `~/db-token.sh`, and tell the agent to set the variable
from it on each command, without printing it:

```sh
DB_PW="$(sh ~/db-token.sh)" java -jar persidom-mcp-server.jar --definition defs/sales --validate
```

This suits a design session, not a running server, which opens connections for as long as it runs. Give a server a
password from [its credentials settings](connections-and-monitoring.md#credentials). Signing in to a cloud database
with renewed tokens is [on the roadmap](../design/roadmap.md#credentials-spec-server-definition-53) (C8).

### Pooled addresses

Some providers offer a second address that goes through a connection pooler. Use the direct one, both to design and for
`pg_dump`. On Neon, the pooled host name contains
[`-pooler`](https://neon.com/docs/connect/connection-pooling), and the direct one doesn't. Persidom MCP hasn't been
tested behind a pooler, and the server has [its own pool](connections-and-monitoring.md#connection-pool).

### Databases that sleep

A database that pauses when idle needs time to wake for the first connection:
[Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)
takes about 15 seconds, or 30 and more after a day. PostgreSQL's driver gives up sooner, so raise both of its limits in
the URL. `connectTimeout` is in seconds and `sslResponseTimeout` in milliseconds:

```text
jdbc:postgresql://<database host>:5432/sales?connectTimeout=60&sslResponseTimeout=60000
```

Or run the command again once the database is awake.

### Clones and branches

A provider's copy feature is a quick way to get a test database:

| Copy | Holds |
|---|---|
| [Aurora clone](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html) | All of production's data |
| [Neon branch](https://neon.com/docs/manage/branches) | All of its parent's data |
| [Neon schema-only branch](https://neon.com/docs/guides/branching-schema-only) (beta) | The structure, no rows |
| [Neon branch with masked data](https://neon.com/docs/workflows/data-anonymization) (beta) | Rows with the columns you choose masked |

The first two keep production safe from your queries, but the rows are the real ones. Mask them, or treat the copy as
[production's data](#what-your-coding-agent-sees).

## Moving to production

The definition doesn't change. `init` wrote its connection as environment variables, with the design database as the
default, and where you keep its password as the password's:

```yaml
connection:
  url: "${env:SALES_DB_URL:-jdbc:postgresql://localhost:5432/sales_design}"
  user: "${env:SALES_DB_USER:-mcp_reader}"
  password: "${env:SALES_DB_PASSWORD:-${keychain:sales-db}}"
```

1. Set all of these variables where the server runs. If the URL is missing, the server uses the design database's
   address. To make a missing one an error instead, remove its default (`"${env:SALES_DB_URL}"`).
2. Use an account made for the server, with only [the grants it needs](connections-and-monitoring.md#credentials).
3. Run `--validate` with production's settings and the server's account, from a machine that can reach it. It
   [checks that the database fits the definition](getting-started.md#check-that-a-database-fits-the-definition): every
   mapped table and column exists, and the account may use them. It lists every problem, and doesn't read your rows,
   except to compare a key counter table, where an entity uses one, with the highest key.

**If the schema has another name in production:** a definition generated without `--schema` doesn't name one, so the
connection decides. On PostgreSQL, add it to the URL: `?currentSchema=prod`. A definition generated with `--schema` has
the name in every mapping file, and can't be pointed at another schema yet (roadmap Z4). If you know the names differ,
leave `--schema` out from the start, and put the design database's schema in the URL the same way.

## Not built yet

- Designing from a file instead of a database, for databases other than PostgreSQL that nobody can copy (roadmap
  [Z5](../design/roadmap.md#database-access-at-design-time)).
- Hiding real values from the coding agent in `call` and `test add` (Z6).
- A schema name set in the descriptor (Z4), and tests behind a connection pooler (Z7).
