> **@KIND@ of an incubator project.** Persidom MCP is independent, not an official Eclipse Foundation or
> EclipseLink project. Commands and formats can still change between releases, and there is no support.

Persidom MCP @VERSION@, built from @COMMIT@.

## What's new since 0.1

- **Code Mode clients** ([#255](https://github.com/djclarke/Persidom-MCP/issues/255), [#256](https://github.com/djclarke/Persidom-MCP/issues/256)). Clients and gateways in which the model writes a program that
  calls the tools, such as OpenCode's Code Mode, now know what every tool returns: each one declares an output schema.
  [Clients that write code](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/connecting-clients.md#clients-that-write-code-code-mode)
  shows how to set one up. The server's instructions also tell agents to read related rows, such as customers with
  their invoices, in one call.
- **Fewer SQL statements** ([#257](https://github.com/djclarke/Persidom-MCP/issues/257)). When a result shows a to-one target, such as an order's customer, the
  server reads it with a join instead of a second statement: an inner join when the foreign key is `NOT NULL`, an
  outer join otherwise. New definitions record which it is. For an existing one, `edit required
  <Entity>.<relationship>` does; without it the server uses outer joins, with the same results.
- **Changed: error results.** A failed call no longer has `structuredContent`. Its text still starts with the code and
  message, and a second text block holds the code and details as JSON. Change a program that read
  `structuredContent.error`
  ([Errors](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/reading-data.md#errors)).

## Files

| File | What it is |
|---|---|
| `persidom-mcp-server-@VERSION@.jar` | The runtime: one JAR with all its dependencies. Needs Java 21 or later; tested on @JAVA_TESTED@ (Eclipse Temurin). |
| `persidom-mcp-skills-@VERSION@.zip` | The design-time skills in [Agent Skills](https://agentskills.io) format, one folder per skill. Unzip into your agent's skills folder, for example `.agents/skills/` or `.claude/skills/`. |
| `LICENSE.md`, `NOTICE.md` | The licenses (EPL-2.0 OR BSD-3-Clause) and the notices for what the runtime bundles. |
| `SHA256SUMS` | SHA-256 of every file above. |

Check a download before you use it:

```sh
sha256sum -c --ignore-missing SHA256SUMS        # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
```

## Getting started

[Getting started](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/getting-started.md#from-a-release) shows how to
run the runtime from this release, and
[Install the skill](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/building-a-definition.md#install-the-skill)
how to use the skills zip or the Claude Code plugin. The skills in this zip download and check this release's runtime
JAR themselves, so they need no clone.

## Upgrading a definition

To move an existing server definition to this release, run `java -jar persidom-mcp-server-@VERSION@.jar upgrade
--definition <dir> --check`, read what changed in this release, then run it without `--check`;
[Upgrading a definition](https://github.com/@REPOSITORY@/blob/v@VERSION@/docs/upgrading.md) has the steps.
