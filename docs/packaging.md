# Packaging a server for others

When a definition is finished and reviewed, `package` turns it into something you can hand to colleagues. They
install it and give their own connection settings. They never see or edit the definition's files. The precise rules
are in [server definition 3.5](../design/server-definition.md#35-building-packages-package).

| Form | What you get | Java on the user's machine | Use it for |
|---|---|---|---|
| `--as image` | A container image on `eclipse-temurin:21-jre`, serving streamable HTTP with OAuth | Not needed | **Recommended for others:** hosting one server that clients reach over HTTP ([Remote HTTP with OAuth](remote-http-oauth.md)) |
| `--as jar` | One executable JAR with the server, the definition and its JDBC drivers | Java 21 or later | A client config or a host that already has Java |
| `--as mcpb` | A desktop bundle (`.mcpb`) for one platform, with its own Java runtime | Not needed | Claude Desktop, where it installs as an extension, and other [MCP Bundle](https://github.com/modelcontextprotocol/mcpb) clients |

```sh
java -jar target/persidom-mcp-server-*.jar package --definition my-server \
  --as mcpb --target macos-aarch64,windows-x64
```

```
Checking my-server (my-server 1.0.0) without its database
  drivers:  org.postgresql.Driver (from my-server/drivers)
  entities: Customer, Order, OrderLine, Product
  tools:    list_entities, describe_entity, find_entity, query_entities, query_open_orders, create_order, update_order
  writes:   create_order, update_order (a desktop bundle asks at install, default off)
  settings: DB_URL, DB_USER, DB_PASSWORD (sensitive)
  downloading OpenJDK21U-jre_aarch64_mac_hotspot_21.0.9_10.tar.gz (Eclipse Temurin jdk-21.0.9+10, macos-aarch64)
Wrote target/packages/my-server-1.0.0-macos-aarch64.mcpb (52.3 MB, Java jdk-21.0.9+10 from Eclipse Adoptium)
...
```

## Bundle or remote server?

![Where it runs: hosted (recommended), MCP clients sign in through an identity provider such as Keycloak and call over MCP and HTTPS with an OAuth token a Persidom MCP server that runs in your network or cloud as a container image or inside your Spring Boot app, reaching the database over JDBC with credentials from vaults and wallets; or local, an MCP client starts the .mcpb or JAR on the user's machine over stdio, connected to the database over JDBC](media/where-it-runs.png)

A container image and a desktop bundle serve the same definition in two different places. **For anyone but yourself, host
it.**

- **Container image: one server for many users (recommended).** It serves streamable HTTP and checks each caller's OAuth
  token, so read and write access can differ per caller ([Remote HTTP with OAuth](remote-http-oauth.md)). The database
  account and password stay with the deployment, not with the users, who install nothing. Any MCP client that can sign in
  or send a token can call it ([Connecting agents and clients](connecting-clients.md)). You can
  [try it in Docker on your own machine](your-repository.md#5-host-it-and-try-it-in-docker) first. To use it from Claude as
  a custom connector, it must be reachable at a public HTTPS address; that has not been tried end to end yet (roadmap H5).
- **Desktop bundle (`.mcpb`): the server runs on each user's machine.** Claude Desktop starts it as a local
  extension and talks to it over stdio, which is the only kind of server the bundle format carries. "Local" means
  where the server process runs. The database can be anywhere the user's machine can reach, but every user must reach it
  and have an account on it. Each user enters their own connection settings, and the password stays on their machine.
  Nothing needs to be hosted, and no OAuth setup is needed, so it is the simple way to start, above all for the data
  owner alone. For other stdio clients, such as an IDE, use the bundled JAR (`--as jar`) instead.

A Spring Boot application can also host the definition itself, with no package at all ([Spring Boot](spring-boot.md)).

## Before you package

- **Set `server.version`** (such as `1.0.0`). It is the package's version, so a changed definition makes a new
  package with a new version.
- **Use `${env:...}` references for connection settings.** They become the questions a desktop bundle asks at
  install, and the environment variables a container reads. A literal password is refused, as when running.
- **Put the JDBC driver in the definition's `drivers/` folder** (`init --drivers` does this), or give
  `--drivers <dir|jar>`. H2 is built in; any other database needs its driver in the package.
- **Choose the writes.** The package carries exactly the writes in `tools.writes` and no more. Nothing at install or
  run time can add an entity or an action ([writes](writes-and-locking.md)).
- **Run the tests** with `--test` ([Testing a definition](testing-a-definition.md)). They check what agents will get;
  the package itself does not carry them.

`package` checks the definition without its database, because the build machine often cannot reach it: the files,
the mappings, entity kinds, locks, queries, reports and writes, against an empty in-memory database. Tables are
checked when the server starts. To check against the real database as well, add
`--validate-against <jdbc-url>`; the account and password come from the definition's environment variables. This is
the [check of `--validate`](getting-started.md#check-that-a-database-fits-the-definition): it finds missing tables,
columns and rights, reads no rows, and is safe to run against production. No package is built when it fails.

## Options

```
java -jar persidom-mcp-server.jar package --definition <dir> --as jar|mcpb|image
  --target <os>-<arch>[,...]   mcpb and image: macos-aarch64, macos-x64, windows-x64, linux-x64, linux-aarch64
  --runtime <target>=<dir>     mcpb: bundle this Java runtime for that target, as is
  --drivers <dir|jar>          JDBC drivers to include (default: as for running, the definition's drivers/)
  --out <dir>                  output folder (default target/packages)
  --author <name>              author a desktop client shows (default: your user name)
  --validate-against <url>     also run the full startup check against this database
  --no-build                   image: write the build context only
  --jvm-options "<options>"    mcpb and image: JVM options in place of the defaults ("" for the JVM's own)
  --registry-name <name>       also write the MCP Registry's server.json (see below), with:
    --remote-url <url>           the hosted server's public address
    --image-ref <ref>            where you push the image
    --bundle-url <url>           the release download folder that holds the desktop bundles
    --registry-description <text>  up to 100 characters (default: from the definition)
```

`--as` can be repeated or given a list (`--as jar,mcpb`). Packages are named `<name>-<version>[-<target>]`.

**You name the targets.** `package` never guesses them from your machine, because the people installing a bundle
are usually on other machines. One machine builds every target. The one exception is the Maven build in
[your own repository](your-repository.md#4-test-and-package-with-maven): `mvn package` always builds a bundle too, for
the machine it runs on unless the build file names targets.

## Bundled JAR

```sh
java -jar persidom-mcp-server.jar package --definition my-server --as jar
java -jar target/packages/my-server-1.0.0.jar            # runs it: no --definition needed
```

The JAR runs like the runtime JAR, with every runtime option (`--writes none`, `--transport http`, `--validate`).
On its first start it unpacks its definition and drivers into `~/.persidom/packages/` (or the temporary
folder when the home folder is not writable), and later starts reuse that folder. A rebuilt package unpacks into a
new folder. The connection settings come from the environment, as for the runtime JAR, for example in a client
config:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "java",
      "args": ["-jar", "/path/to/my-server-1.0.0.jar"],
      "env": { "DB_URL": "jdbc:postgresql://db:5432/sales", "DB_USER": "mcp_reader", "DB_PASSWORD": "..." }
    }
  }
}
```

The bundled JAR carries no Java runtime, and runs on the JVM's own defaults. To cap its heap, put the options in
`args` ahead of `-jar` or in `JDK_JAVA_OPTIONS` ([Running the JVM](running-the-jvm.md#setting-options)).

## Desktop bundle (`.mcpb`)

```sh
java -jar persidom-mcp-server.jar package --definition my-server --as mcpb --target macos-aarch64,windows-x64
```

One `.mcpb` per target, each with:

- **The server, the definition and its drivers**, unchanged.
- **A Java runtime for the target.** By default the **Eclipse Temurin JRE 21**, found through the Adoptium API,
  checked against its published SHA-256 checksum and bundled unchanged (not trimmed). Downloads are cached in
  `~/.persidom/runtimes` (or `PERSIDOM_RUNTIMES`), so the next package downloads nothing. When the
  Adoptium API cannot be reached, the newest cached runtime for that target is used, with a warning.
- **Install-time settings.** Each `${env:NAME}` in the descriptor becomes a field in the install form: *Database
  URL*, *Database user* and *Database password* for the connection, *Tenant* for `tenancy.tenant`, and the variable
  name for anything else. A `:-default` fills the field in. Passwords, and names that look like secrets, are marked
  sensitive, so the client keeps them in the system's credential store, not in a config file.
- **An *Allow changes* setting, off by default,** when the definition has writes. Off, the server starts read-only
  and offers no write tools. On, it offers the definition's writes. The setting can only narrow what the definition
  allows. The database account the colleague connects with still decides what the database lets them change, so
  give a read-only colleague a read-only account.
- **The tool list**, so the client shows it before install. Write tools are marked *[Needs Allow changes]*.
- **JVM options** `-Xmx256m -XX:+UseSerialGC`: a heap capped at 256 MB, which the [load test](load-testing.md) showed
  is plenty for one person, and the collector with the smallest footprint. `--jvm-options` replaces them; they are on
  the bundle's `java` command line, so changing them takes a new package. See [Running the JVM](running-the-jvm.md).

A definition that reads a `${file:...}` secret cannot be packaged as a bundle, since a bundle asks for its
settings instead: use `${env:...}` for the password.

To bundle another Java runtime for a target, such as one your team has already vetted, give
`--runtime <target>=<dir>` with any Java 21 or later runtime image for that platform (a folder with `bin/java` and
a `release` file; on macOS, the folder or its `Contents/Home`). It is copied as is. Building a trimmed runtime with a
JDK's `jlink` (`--jdk`) is not built yet. GraalVM native images are not supported.

### Install it in Claude Desktop as an extension

Claude Desktop installs a `.mcpb` as a **desktop extension**, a local MCP server it manages for you. Everything about
the server is then on one page, **Extensions**, where users find it, change its settings and switch it on or off.

1. Open **Settings**, then **Extensions**. In newer versions of Claude Desktop, this is **Settings → Desktop app**,
   then **Manage** next to **Extensions**.
2. Click **Advanced settings**, and under **Extension Developer** click **Install Extension…**.
3. Choose the `.mcpb` file for your platform, and fill in the form: the database URL, user and password, and
   *Allow changes* when the server has writes.
4. Check that the extension is switched on, and start a new chat so it picks up the tools.

Opening the `.mcpb` file (double click) with Claude Desktop installed starts the same install.

A bundle with a required setting that has no default, such as the database password, installs switched off: Claude
Desktop does not start an extension until its required settings are filled in. To change a setting later, such as
a new password, or to turn *Allow changes* on or off, click the extension on the **Extensions** page.

On a Team or Enterprise plan, an owner can add a custom extension for the whole organization, so colleagues find it
in their **Extensions** list instead of being sent a file. See Anthropic's
[Getting started with local MCP servers on Claude Desktop](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop).

## Container image

```sh
java -jar persidom-mcp-server.jar package --definition my-server --as image --target linux-x64
docker run -p 8080:8080 -e DB_URL=... -e DB_PASSWORD=... my-server:1.0.0
```

The image runs the server over streamable HTTP with OAuth on Eclipse Jetty
([Remote HTTP with OAuth](remote-http-oauth.md)), as the `mcp` system user, from `/opt/persidom` on the
`eclipse-temurin:21-jre` base image. The definition must have `transport.http.auth`: without its issuer and
`publicUrl` the server does not start.

The image sets `JDK_JAVA_OPTIONS` to `-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError`: the heap may take three
quarters of the container's memory, since nothing else runs there, and a server that runs out of memory stops so the
orchestrator starts a fresh one. Give the container 512 MB or more. `--jvm-options` sets other options in the image,
and `docker run -e JDK_JAVA_OPTIONS=...` replaces them at run time. See [Running the JVM](running-the-jvm.md).

`package` writes a build context folder (`target/packages/<name>-<version>-image/`, with its `Dockerfile`) and runs
`docker build` for each target when Docker is on the `PATH`. With one target the image is tagged
`<name>:<version>`; with two, `<name>:<version>-linux-x64` and `<name>:<version>-linux-aarch64`. With `--no-build`,
or without Docker, it prints the `docker build` commands instead. The `Dockerfile` lists the environment variables
the server reads, and settings stay `${env:...}` and `${file:...}` references that the orchestrator supplies as
environment variables and mounted secrets.

## List it in the MCP Registry

The [MCP Registry](https://registry.modelcontextprotocol.io) is a public list of MCP servers that clients and other
catalogs read. **Most servers for a company's own database don't belong there.** For a server that is meant for the
public, `package` can write the `server.json` file that the registry takes. It writes the file only when you give
`--registry-name`, and it never publishes anything: you do that with the registry's own tool.

```sh
java -jar persidom-mcp-server.jar package --definition my-server --as image --target linux-x64 \
  --registry-name io.github.acme/my-server --remote-url https://mcp.example.com/mcp
```

This writes `target/packages/my-server-1.0.0-server.json`:

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.acme/my-server",
  "title": "Acme product catalog",
  "description": "Products, prices and availability from the Acme catalog.",
  "version": "1.0.0",
  "remotes": [ { "type": "streamable-http", "url": "https://mcp.example.com/mcp" } ]
}
```

**The name** is `<namespace>/<server>`, and the registry checks that the namespace is yours when you publish. Use
`io.github.<account>/<server>` to prove it with a GitHub sign-in, or your domain reversed (`com.example/<server>`) to
prove it with a DNS record or a file on your site.

**Say where the server is found**, with at least one of these. Give every form in one `package` command, since each run
writes the file afresh.

| Option | What it lists | What must be there before you publish |
|---|---|---|
| `--remote-url` (recommended) | The hosted server. Users only sign in | The server, running at that public HTTPS address. It must be the same address as `transport.http.publicUrl`, or signing in fails |
| `--image-ref`, with `--as image` | The container image, for people who run it against their own database | The image, public, on Docker Hub, GitHub Container Registry, Quay, or a Google, Azure or Microsoft registry, under the version's own tag |
| `--bundle-url`, with `--as mcpb` | Every desktop bundle built in this run, each with its SHA-256 | Those same files, attached to a GitHub or GitLab release. The URL is the release's download folder, such as `https://github.com/acme/my-server/releases/download/v1.0.0`. A rebuilt bundle has another SHA-256, so upload the ones from this run |

The bundled JAR can't be listed: the registry has no type for it.

**Check the file, then publish it** with
[`mcp-publisher`](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/quickstart.mdx):

```sh
mcp-publisher login github
mcp-publisher publish target/packages/my-server-1.0.0-server.json
```

Before you do, know that:

- **A listed image or bundle is public, and so is the definition inside it:** table and column names, instructions, and
  the defaults of `${env:NAME:-default}` settings, such as a database host. A hosted server's entry shows only its
  address. The file itself never holds those defaults. It names the image's settings and marks which are required and
  which are secret.
- **A published version can't be changed.** Raise `server.version` and package again. The registry reads an `x` in a
  pre-release name, such as `1.0.0-next.1`, as a version range, so `package` refuses it.
- **The description** is the first sentence of `server.instructions` when it fits in 100 characters, else the title.
  `package` prints it. Set your own with `--registry-description`.
- **An image for two targets** needs one tag that covers both. After pushing `my-server:1.0.0-linux-x64` and
  `my-server:1.0.0-linux-aarch64` to your registry, join them with
  `docker buildx imagetools create -t <image-ref> <first> <second>`.
- **An image proves who owns it** with the label `io.modelcontextprotocol.server.name`, which `package` sets when you
  give `--registry-name`. An image built without it can't be listed.

The registry is in preview, so its rules can change. These were checked on 2026-12-23. Another catalog, such as the
Eclipse AI Registry, has its own approval: an entry here doesn't put a server there.

## What is in a package

Every form holds the same pieces:

| Path | What |
|---|---|
| `server/persidom-mcp-server.jar` | The Persidom MCP server |
| `definition/` | The definition, unchanged (hidden files and [`tests/`](testing-a-definition.md) left out), with its `drivers/` |
| `drivers/` | JDBC drivers given with `--drivers` or kept outside the definition |
| `runtime/` | The Java runtime for the target (desktop bundle only) |
| `manifest.json` | The MCP Bundle manifest (desktop bundle only) |
| `package.json` | What was packaged: the definition's name, version and fingerprint, the server JAR's SHA-256 and Persidom MCP release, the release the definition is pinned to (`runtime:`; `package` warns when the two differ), the drivers, whether the monitoring libraries are included, the Java runtime's vendor, version, archive and SHA-256, the JVM options (bundle and image) and whether they are the defaults, the writes, and the build time |
| `NOTICE.md` | Notices for what the package holds |

In the bundled JAR they sit under `persidom-package/`; in an image under `/opt/persidom`.

The server JAR holds the OpenTelemetry and Prometheus libraries only when the definition can send metrics: when
`monitoring.metrics` is `prometheus`, `otlp` or an `${env:...}` reference. With `metrics: none`, the default that
`init` writes, `package` leaves them out and says so (`metrics:  none, so the OpenTelemetry libraries are left
out`). See [running with no monitoring](connections-and-monitoring.md#running-with-no-monitoring).

The audit log's definition fingerprint ([audit](audit.md)) is the same for a packaged definition as for its source,
so audit lines show which definition a package was built from.

## Licenses of what you ship

A package redistributes third-party software, and following its terms is the builder's responsibility. `package`
records what it bundled in `package.json` and `NOTICE.md`, but enforces nothing.

- **Eclipse Temurin** is under the GNU General Public License, version 2, with the Classpath Exception. Its own
  notices are in the bundle's `runtime/legal/` and `runtime/NOTICE`. Another vendor's runtime has its own terms.
- **JDBC drivers** each have their own license. The PostgreSQL driver is BSD-2-Clause; check any other driver you
  include.
- **The server** is under EPL-2.0 OR BSD-3-Clause, with the open source libraries it includes under their own
  licenses.

Persidom MCP is an incubator project: independent, not an official Eclipse Foundation or EclipseLink project.
