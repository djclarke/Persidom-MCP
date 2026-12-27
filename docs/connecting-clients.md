# Connecting agents and clients

A Persidom MCP server speaks the Model Context Protocol, so any MCP client can use it: an IDE such as the
Eclipse Theia IDE or VS Code, Claude Desktop, Claude Code, Claude on the web, ChatGPT, MCP Inspector, or an agent you write
yourself. Nothing in the server is specific to one client or model. This page explains the ways a client can reach a
server, which [package](packaging.md) fits each way, and what works today. Claude gets the most detail because it is
the client we test with; the same commands, arguments and URLs work in the others.

There are two transports, and the choice between them decides most of the rest:

- **Streamable HTTP: the client calls a hosted server.** You deploy one server, and every client calls its URL.
  Each caller signs in with OAuth, and their token decides whether they may write
  ([Remote HTTP with OAuth](remote-http-oauth.md)). The people who use it need no database access, no database
  password and no Java. **This is the recommended way to serve anyone but yourself.**
- **stdio: the client starts the server.** The client runs `java -jar ...` as a child process on the user's machine
  and talks to it over standard input and output. Each user has their own copy of the server, connected straight to
  the database with their own settings. Nothing is hosted, which makes it the quickest way to start, and the server's
  default when no transport is named.

"Local" means where the server process runs, not where the database is. A server started over stdio on a laptop
can connect to a database anywhere the laptop can reach.

## The routes at a glance

| Route | Transport | What you hand out | Clients | Status |
|---|---|---|---|---|
| Hosted server, browser sign-in | Streamable HTTP | A URL, and a client ID unless your identity provider registers clients itself | Claude Code; other clients with OAuth support, such as VS Code and MCP Inspector, take the same settings | Works. Tried with Claude Code and Keycloak, using the [local Docker test](your-repository.md#5-host-it-and-try-it-in-docker) |
| Claude custom connector | Streamable HTTP | A public HTTPS URL; users sign in through the browser | Claude on the web, Claude Desktop, Claude mobile | Not tried end to end yet (roadmap H5) |
| Hosted server, token in a header | Streamable HTTP | A URL and a way to get a token (`package --as image`) | Claude Code, VS Code, MCP Inspector, any client that can send an `Authorization` header | Works. Tried end to end with the [AdventureWorks HTTP sample](../samples/adventureworks/http/README.md) |
| Local server over HTTP, no sign-in (`--no-auth`) | Streamable HTTP | Nothing: the server listens on `127.0.0.1` only | MCP Inspector or Claude Code on the same machine | Works, for testing only |
| Client config with a JAR | stdio | The bundled JAR (`package --as jar`), or the runtime JAR plus a definition folder | Eclipse Theia, VS Code, Claude Code, Claude Desktop, the ChatGPT desktop app, MCP Inspector, your own agent, any stdio client | Works. Needs Java 21 on the user's machine |
| Desktop bundle (Claude Desktop extension) | stdio | A `.mcpb` per platform, with its own Java runtime (`package --as mcpb`) | Claude Desktop and other [MCP Bundle](https://github.com/modelcontextprotocol/mcpb) clients | Works |

## Which one to choose

![Where it runs: hosted (recommended), MCP clients sign in through an identity provider such as Keycloak and call over MCP and HTTPS with an OAuth token a Persidom MCP server that runs in your network or cloud as a container image or inside your Spring Boot app, reaching the database over JDBC with credentials from vaults and wallets; or local, an MCP client starts the .mcpb or JAR on the user's machine over stdio, connected to the database over JDBC](media/where-it-runs.png)

- **Several people, or anyone who should not have the database password:** one hosted server, from the container image or
  [inside your Spring Boot application](spring-boot.md), behind your identity provider. The database account stays with
  the deployment, each caller gets read or write access through their own sign-in, and a new version is deployed once
  for everyone. [Your own repository](your-repository.md#5-host-it-and-try-it-in-docker) sets it up and tries it in
  Docker on your machine first.
- **Just you, or a start without anything to host:** run the server directly. In Claude Desktop that is the desktop
  bundle, which installs as an extension, asks for your database settings and keeps the password in your system's
  credential store. In an IDE such as Eclipse Theia or VS Code, in Claude Code or in your own agent, it is a client
  config that starts the bundled JAR. Everyone who runs it this way needs a database account and a network path to
  the database. The same definition can be hosted later.

The [packaging guide](packaging.md) compares the bundle and the hosted server in its section "Bundle or remote
server?", and shows how to build each package.

## Eclipse Theia

Add the server to `.theia/settings.json` in the folder you open, or to your user settings:

```json
{
  "ai-features.mcp.mcpServers": {
    "sales": {
      "command": "java",
      "args": ["-jar", "/path/to/persidom-mcp-server.jar", "--definition", "/path/to/sales-mcp"]
    }
  }
}
```

- Theia uses a folder's own settings only when you trust the folder.
- Use full paths. If Theia doesn't find `java`, give its full path too.
- Add an `env` block only for settings the definition doesn't have. Leave passwords out of it: keep them in your computer's
  keychain or in a file ([Credentials](connections-and-monitoring.md#credentials)).
- A new server starts when you reload Theia, or with **MCP: Start MCP Server** in the Command Palette.
- **Then give the agent its tools.** No agent has them until you do: in the AI chat, type `@Theia`, open the capabilities (the
  tools icon under the input), and tick your server under **MCP**. Without this the agent says that it can't reach the data.

Theia asks before each tool call. This was checked with a build of Theia 1.78.1 on the skill's sample database.

The [retrieval agent sample](../samples/retrieval-agent/README.md) runs in the AI chat of the [Eclipse Theia IDE](https://theia-ide.org).
`theia/setup.sh` writes a `.theia/settings.json` that starts the server over stdio, with the read tools allowed
without asking and the write tools set to ask first. Theia does not pass the server's instructions to the model, so
`setup.sh` copies them into the chat agent's prompt. See the sample's README. Theia doesn't show
[interactive results](interactive-results.md) yet; answers come as text.

Theia can also call remote MCP servers by URL, with a token or OAuth. That has not been tried with Persidom MCP
(roadmap S7). Theia AI also reads Agent Skills (alpha in Theia), so the design-time skill can run there
([Building a server definition](building-a-definition.md#use-the-skill)).

## VS Code

VS Code's chat (GitHub Copilot) uses MCP servers too. Run **MCP: Add Server** from the Command Palette and choose
*HTTP* with the hosted server's URL, or *Command (stdio)* with the same `java -jar ...` command and environment as a client
config. Over HTTP, VS Code can sign in through the browser: register the redirect URIs `http://127.0.0.1:33418/` and
`https://vscode.dev/redirect` for its client at your identity provider. It can also send an `Authorization: Bearer
<token>` header. VS Code can prompt for a password or token and keep it
in its secret storage instead of the config file. VS Code's [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
has the file formats. This has not been tried with Persidom MCP yet ([roadmap N3](../design/roadmap.md#agent-neutral)).

## ChatGPT and Codex

**ChatGPT desktop app.** The app, which includes Codex, starts a server on your machine over stdio. Add it under
**Settings → MCP servers → Add server**, or in `~/.codex/config.toml`, the file the app shares with the Codex command
line:

```toml
[mcp_servers.sales]
command = "java"
args = ["-jar", "/path/to/sales-1.0.0.jar", "--writes", "none"]

[mcp_servers.sales.env]
DB_URL = "jdbc:postgresql://db:5432/sales"
DB_USER = "mcp_reader"
DB_PASSWORD = "..."
```

Give the full path to `java` if the app doesn't find it, and restart the app after a change. `/mcp` in the message box
lists the connected servers. `--writes none` gives a read-only view of a definition that has writes; leave it out to
allow them. The password stays in that file unless the descriptor reads it from your computer's keychain with
`${keychain:...}` or from a `${file:...}` secret ([Credentials](connections-and-monitoring.md#credentials)). This was
tried on a Mac with the [Chinook sample](../samples/chinook/README.md) (2026-12-23), including its
[interactive results](interactive-results.md). OpenAI's [MCP page](https://learn.chatgpt.com/docs/extend/mcp) has the
other settings.

**ChatGPT on the web.** ChatGPT calls servers from OpenAI's side, so it needs a hosted server with a public HTTPS
address, or OpenAI's [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels). Which plans
allow a custom server, and whether they allow writes, is on OpenAI's
[help page](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). This has not been
tried with Persidom MCP yet.

## Claude Desktop

**Desktop bundle, installed as an extension.** Claude Desktop installs a `.mcpb` as a desktop extension. In
**Settings → Extensions** (in newer versions, **Settings → Desktop app**, then **Manage** next to **Extensions**),
click **Advanced settings**, then **Install Extension…**, choose the file and fill in the form: the database URL,
user and password, and *Allow changes* when the definition has writes. A bundle with a required setting that has no
default, such as the password, installs switched off, so check that it is on, then start a new chat. The extension
stays on that page, where the user changes its settings later. See
[Install it in Claude Desktop as an extension](packaging.md#install-it-in-claude-desktop-as-an-extension).

**Config file.** Without a bundle, add the server to the `mcpServers` section of `claude_desktop_config.json`,
with `java` as the command and the bundled JAR as its argument, as in [Bundled JAR](packaging.md#bundled-jar).
This needs Java 21 or later and leaves the password in the config file unless the descriptor reads it from your
computer's keychain with `${keychain:...}` or from a `${file:...}` secret
([Credentials](connections-and-monitoring.md#credentials)).

Claude Desktop may start more than one copy of a stdio server, for example for Cowork. A client/server database
such as PostgreSQL needs nothing for this; an embedded H2 file needs `;AUTO_SERVER=TRUE`
([Getting started](getting-started.md#connect-an-mcp-client)).

**Hosted server.** Claude Desktop reaches a hosted server as a custom connector, the same as Claude on the web,
not through its config file. See [Claude custom connector](#claude-custom-connector) below.

## Claude Code

**Hosted server, signing in through the browser.** Add the URL, then sign in:

```sh
claude mcp add --transport http --client-id <client ID> sales https://mcp.example.com/mcp
claude mcp login sales
```

`/mcp` inside Claude Code signs in too. Claude Code renews its token by itself. It is a public OAuth client with PKCE and
a redirect to `http://localhost:<port>/callback` on any free port, so the client at your identity provider must:

- have no secret, and allow `http://localhost:*` as a redirect;
- give its tokens the server's public URL as audience;
- allow the scope `offline_access` when the identity provider advertises it, because Claude Code then asks for it.
  Without it Keycloak refuses the sign-in with `invalid_scope`.

Leave `--client-id` out when your identity provider supports dynamic client registration or client ID metadata
documents. The [local Docker test](your-repository.md#5-host-it-and-try-it-in-docker) sets up a Keycloak client like this
one, and is how this was tried. See also Claude Code's own [MCP page](https://code.claude.com/docs/en/mcp).

**Streamable HTTP with a token.** For a script, or an identity provider that can't register Claude Code, point Claude Code at the server's URL and send an access token in a header:

```sh
claude mcp add --transport http sales https://mcp.example.com/mcp --header "Authorization: Bearer $TOKEN"
```

The [AdventureWorks HTTP sample](../samples/adventureworks/http/README.md#connect-an-mcp-client) gets the token
from its Keycloak realm with a demo-only password grant. A token expires (an hour in the sample), and then the
server answers `401` until you add the server again with a new one. Prefer the browser sign-in for people.

**stdio.** Add the server with `claude mcp add`. Everything after `--` is the command that starts it:

```sh
claude mcp add sales -e DB_URL=jdbc:postgresql://db:5432/sales -e DB_USER=mcp_reader -e DB_PASSWORD=... \
  -- java -jar /path/to/sales-1.0.0.jar
```

With `--scope project`, Claude Code writes the entry to `.mcp.json` in the project, which you can commit so the
team shares it. Keep the password out of that file: read it from an environment variable that each developer sets,
or from a `${file:...}` secret in the descriptor. Add `--writes none` after the JAR for a read-only view of a
definition that has writes.

Claude Code does not install `.mcpb` bundles, so use the bundled JAR or the runtime JAR with `--definition`.

**Local HTTP without sign-in.** For testing on one machine, a server started with
`--transport http --no-auth` listens on `127.0.0.1` only, and Claude Code or MCP Inspector can call
`http://127.0.0.1:8080/mcp` with no token. It is read-only unless you add `--writes definition`. Don't use this for
shared data. See [On your own machine, without sign-in](remote-http-oauth.md#on-your-own-machine-without-sign-in).

**The design-time skill.** Claude Code is also where we build definitions: the
[create-mcp-for-database](../skills/create-mcp-for-database/SKILL.md) skill runs in a clone of this
repository. It is in the open Agent Skills format, so other coding agents can run it too
([Building a server definition](building-a-definition.md#use-the-skill)). That is design time, not a connection to a
finished server.

## Claude custom connector

Claude on the web, Claude Desktop and Claude mobile reach a hosted server as a custom connector, added by its URL.
The connection is made from Anthropic's servers, not from the user's machine, so:

- the server needs a **public HTTPS address** that Anthropic's servers can reach, and so does the identity
  provider's discovery metadata. A server on `localhost`, or only on your company network, can't be used this way;
- the identity provider must let Claude register as a client: dynamic client registration, a client ID metadata
  document, or a client ID that the person adding the connector enters, with the redirect URI
  `https://claude.ai/api/mcp/auth_callback`.

The server side is built: the `401` challenge, the protected resource metadata that names the identity provider,
and token validation with read and write access per caller. Using it as a Claude connector end to end, with setup
pages for common identity providers, is roadmap H5 and has not been tried yet. Anthropic's own requirements are in
[Authentication for connectors](https://claude.com/docs/connectors/building/authentication).

## Your own agent

**The retrieval agent sample.** [samples/retrieval-agent](../samples/retrieval-agent/README.md) is a small Java
application built with [LangChain4j](https://docs.langchain4j.dev) that runs a logged agent loop against a local
model in Ollama. It starts the Persidom MCP server as a child process over stdio
(`StdioMcpTransport`), with the server JAR, the definition and any extra options such as `--writes none` taken from
`agent.properties`. Everything, model included, runs on one machine. It is a template for an agent that runs
beside its own server.

**The event agent sample.** [samples/event-agent](../samples/event-agent/README.md) uses the same stack for an
agent that nobody asks: a watcher calls named queries on a schedule, without the model, and starts the agent when a
row starts matching, such as an order becoming overdue. It shows where each part runs: the server runs the queries
and stays stateless, the watcher remembers what it has seen, and the agent runs only when something happened.

**The Jakarta agent sample.** [samples/jakarta-agent](../samples/jakarta-agent/README.md) is an agent written with
[Jakarta Agentic AI](https://jakarta.ee/specifications/agentic-ai/1.0/), the Jakarta EE API for agents, and deployed
as a WAR on Payara Micro. It connects to a Persidom MCP server that is already running, over streamable HTTP with
the MCP Java SDK, so it is a template for an application on its own server that uses a shared Persidom MCP server.
A decision phase asks the database whether an order is still overdue, without the model, and only then does the
model choose which read tools to call. Jakarta Agentic AI 1.0 is not final, and has no tool calling of its own
yet, so the sample's README says what will change.

**A Spring AI application.** See [Spring AI](#spring-ai) below.

**Any MCP client library.** An agent in any language can start the server over stdio, or call a hosted server over
streamable HTTP with a bearer token, using its language's MCP SDK. The server's generated instructions, sent when
the client connects, tell the model which entities, queries, reports and writes exist.

The retrieval agent over streamable HTTP is not in the sample yet (roadmap S7).

## Spring AI

A Spring Boot application that uses [Spring AI](https://docs.spring.io/spring-ai/reference/mcp/mcp-client-boot-starter-docs.html)
can call a Persidom MCP server like any other MCP server. Nothing of Persidom's goes into the application. Add Spring
AI's client starter, then name the server in `application.yml`. These steps were run with Spring AI 2.1.1 on Spring
Boot 4.2.1.

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
```

To serve a definition from *inside* a Spring Boot application instead, see [Spring Boot](spring-boot.md).

**stdio.** The application starts the server as a child process:

```yaml
spring.ai.mcp.client.stdio.connections:
  sales:
    command: java
    args: ["-jar", "/path/to/sales-1.0.0.jar", "--writes", "none"]
    env:
      DB_PASSWORD: ${SALES_DB_PASSWORD}
```

**Streamable HTTP.** `url` is the server's address without the path. The path is `endpoint`, `/mcp` unless you set it:

```yaml
spring.ai.mcp.client.streamable-http.connections:
  sales:
    url: https://mcp.example.com
```

The bearer token goes in through a request customizer, which runs for every request, so it can return a fresh token
each time. `accessTokens` stands for wherever your application gets them:

```java
@Bean
McpSyncHttpClientRequestCustomizer bearerToken(AccessTokens accessTokens) {
    return (request, method, endpoint, body, context) ->
            request.header("Authorization", "Bearer " + accessTokens.current());
}
```

It applies to every HTTP connection of the application, so with several servers check `endpoint` before sending a
token. For Spring Security's OAuth client, the community project described in Spring AI's
[MCP security](https://docs.spring.io/spring-ai/reference/mcp/security.html) page has ready-made customizers for the
client credentials and authorization code flows. They have not been tried with Persidom MCP.

**Give the tools to the model.** Spring AI offers the tools of all connected servers as one `ToolCallbackProvider`:

```java
ChatClient chat = ChatClient.builder(chatModel).defaultTools(tools).build();   // tools: the ToolCallbackProvider bean
```

**Leave out the write tools.** The server decides first: with `--writes none`, or a token without the write scope, the
write tools aren't offered at all. Prefer that, because the model can't get around it. An application whose token may
write, but whose model should not, can also filter on the hint that Persidom sets on every read tool:

```java
@Bean
McpToolFilter readToolsOnly() {
    return (connection, tool) -> tool.annotations() != null
            && Boolean.TRUE.equals(tool.annotations().readOnlyHint());
}
```

## MCP Inspector

[MCP Inspector](https://github.com/modelcontextprotocol/inspector) (`npx @modelcontextprotocol/inspector`) lets you
call tools by hand. Use *Streamable HTTP* with the server's URL and an `Authorization: Bearer <token>` header, or the
stdio transport with the same command as a client config. For a quick look without any client, the
`call` command runs one tool from the command line ([Building a server definition](building-a-definition.md)).

## Clients that write code (Code Mode)

Some clients and gateways, such as OpenCode, Claude Code and Cloudflare's, let the model write a program that calls the
tools, which saves tokens when a question takes many calls or reads many rows. This works with a Persidom MCP server as
it is. [Code Mode](code-mode.md) has the clients and how to turn it on, examples, and the savings we measured.

## Several servers at once

A client can have several servers connected that all have customers and products. Each tool's description starts with
its server's title, for example "Chinook music store: Invoice count and total sales (USD) per year", so the agent can
tell them apart even in a client that doesn't pass on the server's own instructions. To help it choose:

- **Give each definition a title that names the business and the data**, such as "Acme online store"
  ([the descriptor](building-a-definition.md#the-descriptor)).
- **Give each server a clear name in the client's settings**, such as `acme-store` rather than `db1`. Clients show that
  name with the tools.
- **Name the source at the start of a chat:** "Using the Chinook music store, how have our sales changed?" A question
  about "our customers" fits every server that has customers.
- **Switch off servers you don't need** for that chat, above all ones that can write.

## Read and write access on each route

Servers are read-only unless the definition enables writes in `tools.writes` ([Writes](writes-and-locking.md)).
Every route can only narrow that set, never widen it, and the database account's grants still apply.

| Route | Who decides whether a user may write |
|---|---|
| Desktop bundle | The user, with *Allow changes* (off by default), and the database account they enter |
| Client config | Whoever writes the config: `--writes none` makes it read-only. Each user's database account |
| Hosted server | The caller's token: write tools need the write scope or role. A caller without it doesn't see them. One deployment serves readers and writers |

On a hosted server every caller uses the deployment's one database account, so give each person read or write
rights through the identity provider, not through separate servers.

## Where the database password lives

| Route | Password |
|---|---|
| Desktop bundle | Entered at install, kept in the system's credential store by the client |
| Client config | In your computer's keychain (`${keychain:...}`, stored with `persidom secret set`), in a file the descriptor reads with `${file:...}`, or in the client's config as an environment variable |
| Hosted server | With the deployment only, as an environment variable, a mounted secret, or in a secrets server such as OpenBao (`${openbao:...}`). Users never see it |

## Not built yet

- **A Claude custom connector end to end** (roadmap H5): the server side is built, but it hasn't been tried
  against Claude, and the sample realm has no dynamic client registration.
- **Browser sign-in in the AdventureWorks HTTP sample** (roadmap H7): it passes a token in a header. The
  [local Docker test](your-repository.md#5-host-it-and-try-it-in-docker) of a generated repository does have it.
- **The skill without a clone** (roadmap P9): the design-time skill as a Claude Code plugin, and a skill that no
  longer assumes a clone. The runtime JAR and a skills zip are released ([From a release](getting-started.md#from-a-release)).
- **The retrieval agent and Theia over streamable HTTP** (roadmap S7). Both use stdio today.
- **VS Code, and the skill in agents other than Claude Code** (roadmap N3): the documented steps follow each tool's
  own docs, but have not been tried end to end.

Persidom MCP is an incubator project: independent, not an official Eclipse Foundation or EclipseLink project.
