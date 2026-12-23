# Your own repository

A server definition is a folder of reviewable files, so it belongs in git, next to the application that owns the
database. The design-time skill generates it straight into a repository you choose: it checks what your machine has,
works on its own branch, commits each step you accept with the decision behind it, and writes a Maven build so you
test and package the server from your own code base. You need no clone of Persidom MCP.

The skill runs the commands on this page for you, and you can run every one of them yourself. The precise rules are in
[server definition 3.6](../design/server-definition.md#36-generating-into-a-git-repository).

The journey, from the user's side ([decision J](../design/decisions.md#j-the-new-user-journey)):

1. [Install the skill](building-a-definition.md#install-the-skill).
2. [Check what runs locally](#1-check-what-runs-locally).
3. [Choose or create the repository](#2-choose-or-create-the-repository).
4. [Build the server, one commit per step](#3-one-commit-per-step) ([Building a server definition](building-a-definition.md)).
5. [Test and package it with your own build](#4-test-and-package-with-maven).
6. [Host it, and try that on your machine first](#5-host-it-and-try-it-in-docker) (recommended), or run it directly from
   the JAR or the desktop bundle.
7. Later, [move it to a newer runtime release](upgrading.md) in one reviewed commit.

Below, `persidom` stands for `java -jar persidom-mcp-server.jar`; the skill finds the JAR with its
`scripts/persidom-runtime.sh`.

## 1. Check what runs locally

```sh
persidom secret set keychain:sales-db        # once: asks for the password, without showing it
persidom check --url jdbc:postgresql://localhost/sales --user mcp_reader --password-from keychain:sales-db \
  --drivers postgresql-42.7.15.jar
```

```
Persidom MCP 0.1.0 prerequisites on mac:
  ok        java      21.0.5 (Eclipse Adoptium) at /Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
  ok        git       git version 2.47.1
  ok        maven     Apache Maven 3.9.9
  ok        gh        gh version 2.63.0, signed in to github.com
  optional  glab      glab not installed (only needed to create the repository or open a pull request; plain git works without it)
            -> brew install glab, then glab auth login (optional)
  ok        driver    org.postgresql.Driver 42.7 (from postgresql-42.7.15.jar)
  ok        password  found in ${keychain:sales-db}
  ok        database  PostgreSQL 16.4 at jdbc:postgresql://localhost/sales as mcp_reader
Everything the skill needs is here.
```

`check` looks for Java 21 or later, git, Maven, the database's JDBC driver and the database itself, and for `gh` and
`glab`, which are optional. For each missing piece it says how to get it on your platform (Eclipse Temurin for Java),
and it exits with code 1 while anything required is missing. It installs nothing. The password can also be in a file or a
variable ([Where the password comes from](building-a-definition.md#where-the-password-comes-from)). With an existing definition, give
`--definition <dir>` instead of the connection options, and it reads them from the descriptor.

Java older than 21 cannot start the runtime at all: `java -jar` fails with `UnsupportedClassVersionError`. The skill looks
for Java before it runs this, and [offers to download one](building-a-definition.md#use-the-skill). Without the skill,
install Java 21 or later ([Eclipse Temurin](https://adoptium.net)) first.

## 2. Choose or create the repository

Use a repository you already have, a local checkout or a URL that git clones with your own credentials:

```sh
persidom repo start --repo ~/work/sales-app --path mcp/sales
persidom repo start --repo https://github.com/acme/sales-app.git --path mcp/sales   # clones into ./sales-app
```

```
Repository: /Users/me/work/sales-app (default branch main)
Branch:     persidom/sales (new, from main)
Definition: /Users/me/work/sales-app/mcp/sales
```

`repo start` refuses a working tree with uncommitted changes, a path that already holds other files, and a repository
with no commits yet. It switches to the definition's own branch, `persidom/<name>` unless you give `--branch`, and
never works on the default branch. To carry on later, [run it again](#carry-on-later).

For a new repository, create it on your host. Or, when `gh` (GitHub) or `glab` (GitLab) is installed and signed in,
the skill asks whether to create it for you:

```sh
persidom repo create sales-mcp                    # private, with a README, cloned into ./sales-mcp
persidom repo create acme/sales-mcp --host gitlab
```

It uses your own sign-in and stores no token. Repositories are private unless you pass `--public`. A cloud session
without your sign-in asks you to create the repository yourself.

## 3. One commit per step

Each step you accept is one commit: `init`, each `edit`, the entity kinds, queries, reports and writes. On the skill's
[short path](building-a-definition.md#the-short-path-to-a-first-server) the first commit holds the whole first server, and
its body lists what was left at a default without asking you. `repo commit`
first validates the whole definition against the database, as `--validate` does, then runs its
[tests](testing-a-definition.md), as `--test` does, and commits only if both pass, so every commit in the history is
a working definition. A right that only a write needs doesn't stop a commit, because the account you design with often
has none. The Maven build below runs `--validate` itself, which does check them. A query, report or write is committed
together with [the test the skill writes for it](testing-a-definition.md#tests-the-skill-writes).

```sh
persidom repo commit --definition mcp/sales --step kinds --subject "Country and Currency are reference data" \
  --body "Asked: can countries or currencies change while the server runs?
Answer: only with a release.
Applied: edit set-kind Country,Currency reference
Checked: --validate passed"
```

```
kinds: Country and Currency are reference data

Asked: can countries or currencies change while the server runs?
Answer: only with a release.
Applied: edit set-kind Country,Currency reference
Checked: --validate passed

Skill-Step: kinds
Runtime: 0.1.0
Definition-Fingerprint: sha256:4f1c...e9
```

- The subject is `<step>: <change>`, at most 72 characters. The steps are `init`, `edit`, `kinds`, `tenancy`,
  `queries`, `reports`, `writes`, `history`, `tests`, `build`, `ci` and `runtime`.
- The body records what the skill asked and what you answered, so the history is the design record: a reviewer reads
  why each tool and write exists without the conversation that produced it.
- The trailers name the step, the runtime release and the definition's fingerprint, the same fingerprint the
  [audit log](audit.md) records for every call. Read them with `git log --format='%(trailers)'`. Add your own, such
  as a co-author, with `--trailer 'Key: value'`.
- Only the definition folder (and any `--include` paths) is committed; other changes in your working tree stay as
  they are.
- The first commit writes a `.gitignore` in the definition folder for JDBC driver JARs, local secret files and build
  output. The definition itself holds no secret, so it is safe to commit as it is.

### Carry on later

Run the same `repo start` again (with the same `--branch`, if you gave one). It switches to the definition's branch and
shows where you stopped:

```
Repository: /Users/me/work/sales-app (default branch main)
Branch:     persidom/sales (already checked out)
Definition: /Users/me/work/sales-app/mcp/sales (existing definition)
Steps committed so far, newest first (git log -- mcp/sales has each question and answer):
  9b1f0c2 kinds: Country and Currency are reference data
  41d7e3a init: 6 entities from sales
Not committed, in the definition:
   M mcp/sales/model/Customer.xml
  The last edit was: edit describe Customer "A customer account"
  See them with git diff; keep them with repo commit, or take back the last edit with edit undo.
```

An edit you had not committed when a session closed is still there. On the definition's own branch, `repo start` shows
uncommitted changes, inside and outside the definition's folder, and leaves them as they are. On any other branch it
still refuses them, because switching branches could carry them along.

### Take back a step

```sh
persidom edit --definition mcp/sales undo        # the last edit, not committed yet
persidom repo undo --definition mcp/sales        # the last committed step
```

- **[`edit undo`](building-a-definition.md#take-back-an-edit)** puts back the mapping files the last edit changed.
- **`repo undo`** takes back everything in the last step's commit, its tests, write files and `--include` files too. It
  makes a new commit, `<step>: take back <change>`, so the history keeps both the decision and its reversal. Give the
  reason with `--body`. Run it again to take back the step before.

`repo undo` validates and tests the older definition first, and changes nothing if that fails. It also refuses when the
definition has uncommitted changes, when the last commit to the definition was not made with `repo commit` (use `git
revert`), and for the first step, which made the definition. Your changes in other files stay as they are.

### Merging

Keep the step commits when you merge: use a merge commit or a rebase merge rather than a squash, so the trail stays.
Changes you make by hand need no special form.

## 4. Test and package with Maven

```sh
persidom repo build-file --definition mcp/sales
persidom repo commit --definition mcp/sales --step build --include pom.xml --include .gitignore \
  --subject "validate and package with Maven"
```

`repo build-file` writes a `pom.xml` at the root of the repository, with no code to compile:

`mvn package` (or `mvn verify`, which runs the same steps) then:

1. downloads the pinned Persidom MCP release from [GitHub Releases](https://github.com/djclarke/Persidom-MCP/releases)
   into `~/.persidom-mcp/runtime/` (the same cache as the skill) and checks it against the release's `SHA256SUMS`;
2. copies the JDBC driver from Maven Central into the definition's `drivers/`;
3. validates the definition against its database, then runs its [tests](testing-a-definition.md) with `--test`
   (each rolled back), with a JUnit report in `target/persidom-tests/`;
4. [packages](packaging.md) the server in `target/packages/`:
   - as one runnable JAR;
   - as a [desktop bundle](packaging.md#desktop-bundle-mcpb) (`.mcpb`) with its own Java runtime, which Claude Desktop
     installs as an extension and which connects straight to the database;
   - with `repo build-file --hosted`, also as the files of a [container image](packaging.md#container-image), which
     `docker build` turns into the hosted server ([section 5](#5-host-it-and-try-it-in-docker)).

- **The runtime is pinned** in the `persidom-mcp.version` property: the definition's `runtime:` release (see
  [Upgrading a definition](upgrading.md)), or for a definition with none, the release that wrote the build file. A
  release that fails its checksum is deleted and not used. Move both with `persidom upgrade`, in its own commit with
  step `runtime`; `repo build-file --runtime` refuses a release other than the definition's.
- **The database settings** come from the environment, as the descriptor says, so the same build runs on your
  machine and in CI with the CI system's secrets. `-DskipTests` skips the database check and the tests.
- **The desktop bundle is for one platform.** By default that is the platform the build runs on, so the file you build
  installs on your own machine. To build for other people, name their platforms with
  `repo build-file --target macos-aarch64,windows-x64`, which sets the `mcpb.targets` property in the `pom.xml`, or
  for one build with `-Dmcpb.targets=...`. Each platform is its own file, larger than the JAR because of the Java
  runtime in it. The first build for a platform downloads that runtime from Eclipse Adoptium; later ones use the copy
  in `~/.persidom/runtimes`.
- **Without the bundle:** `mvn package -Dmcpb.skip=true`, or set `mcpb.skip` to `true` in the `pom.xml`, for example
  on a CI machine that cannot reach `api.adoptium.net`. The build file sets it for a definition with `${file:...}`
  secrets, which a bundle cannot read, and the bundle is also left out on a platform that has no bundle (for example
  Windows on ARM) unless you name targets.
- **Your own runtime build:** `mvn verify -Dpersidom-mcp.jar=<path to the JAR>`.
- **A repository that already has a `pom.xml`** (a Java application) keeps it: `repo build-file` never overwrites a
  build file it did not write. Give `--out mcp/pom.xml` to write it beside the definition instead. If that application is
  on Spring Boot, it can also [serve the definition itself](spring-boot.md).
- **Behind a proxy,** give Maven `-Dhttps.proxyHost=... -Dhttps.proxyPort=...` (for example in `MAVEN_OPTS`).
- The driver is the version of the JAR in the definition's `drivers/` folder, if the build file can tell it from the JAR or
  its file name (`postgresql-42.7.8.jar`), or else the usual driver for the URL; give
  `--driver groupId:artifactId:version` for another. H2 needs none, since the runtime bundles it.

The runtime must be a release: in a development build of the runtime, give `--runtime <release>`.

## 5. Host it, and try it in Docker

The recommended way to run a server for others is one hosted server that clients reach over HTTP, each caller signed in
with OAuth: nobody else needs access to the database or its password
([Which one to choose](connecting-clients.md#which-one-to-choose)). One command prepares the repository for it:

```sh
persidom repo hosted --definition mcp/sales
persidom repo build-file --definition mcp/sales --hosted
mvn package
docker compose -f hosted/sales/compose.yaml up -d --build
```

`repo hosted` needs `server.version` in the descriptor, and does two things:

- **It adds `transport.http` with OAuth to `persidom.yaml`.** The public URL and the identity provider come from the
  environment (`MCP_PUBLIC_URL`, `MCP_OAUTH_ISSUER`), so your machine and production run the same package. Callers who
  may write need the scope `<name>:write`; `MCP_OAUTH_WRITE_CLAIM` names another claim, such as a role. `type: stdio`
  stays the default, so the same definition still runs directly. A transport with settings of its own is not changed:
  the command prints what to put there.
- **It writes `hosted/<name>/`**, a local test: a Compose file that runs your packaged server beside
  [Keycloak](https://www.keycloak.org), an open source identity provider, with a realm made for this definition. Both
  listen on `127.0.0.1` only. `--out` names another folder, outside the definition.

The realm has a user `reader` (password `reader`), and `writer` (password `writer`) when the definition has writes. They,
and Keycloak's development mode, are for this test only. Run the command again after you add writes.

With an [`access`](remote-http-oauth.md#tools-and-entities-per-caller) block, both users get the realm role of **every**
grant, so `reader` can read all that the grants give. To see what one grant gives, take roles away: open
`http://localhost:8180/admin` (`admin` / `admin`), choose the definition's realm, then **Users**, `reader` and **Role mapping**. Sign in
again afterwards, because a token keeps the roles it was issued with.

**The database.** The Compose file passes on the variables your descriptor reads, so set them as for `mvn package`, or
keep them in `hosted/<name>/.env`, which git ignores. Inside a container `localhost` is the container, so a database on
your own machine is `host.docker.internal`. The Compose file makes that change to the default URL in the descriptor; for
any other URL, set `DOCKER_DB_URL`. The database must also accept connections from Docker's network.

**Connect a client.** With Claude Code, for example:

```sh
claude mcp add --transport http --client-id mcp-client sales http://localhost:8080/mcp
claude mcp login sales          # opens the browser: sign in as reader / reader
```

Other clients on your machine take the same URL and client ID ([Connecting agents and clients](connecting-clients.md)).
Claude's custom connectors can't reach this test, because they call from Anthropic's servers. If the server doesn't
start, `docker compose -f hosted/sales/compose.yaml logs mcp` says why. `docker compose -f hosted/sales/compose.yaml down`
stops both.

**In production** you run the same image with your own `MCP_PUBLIC_URL` (an HTTPS address), `MCP_OAUTH_ISSUER` and
database settings, and register your clients at your identity provider ([Remote HTTP with OAuth](remote-http-oauth.md)).

**In a Spring Boot application** (`target: spring-boot`), the application is the server, so `repo hosted` writes only the
Keycloak part and prints the Spring Security settings that go with it ([Spring Boot](spring-boot.md)). Signing in to a
Spring Boot application with this Keycloak has not been tried yet.

## Not yet

These are on the [roadmap](../design/roadmap.md#definition-repositories-spec-server-definition-36):

- Pushing the branch and opening the pull or merge request from the skill (D3). Push with `git push -u origin
  persidom/<name>` and open it on your host; ask for a merge commit or rebase merge.
- A CI template that runs the same build, tests included, on every pull request (D4, T4).
- Gradle, on request.
