# Code Mode

In *Code Mode* the model writes a small program that calls your server's tools, instead of calling them one at a time.
Only what the program returns goes back to the model. A question that takes many calls, or reads many rows, then needs
far fewer tokens and far fewer turns.

Persidom MCP works with Code Mode as it is. There is nothing to turn on in the server and nothing to add to the
definition. The client or a gateway runs the program, and each call the program makes is an ordinary MCP tool call.

## How Persidom MCP fits Code Mode

| What Code Mode needs | What a Persidom server gives it |
|---|---|
| To know what a call returns before making it | Every tool declares an [output schema](reading-data.md#output-schemas), which clients turn into typed functions. A report's columns, a named query's shape and a write's result are all described |
| Results a program can use | JSON that matches the schema, with paging by `nextCursor`. Decimals are text, so no digits are lost |
| Errors a program can catch | A failed call starts with a code, and repeats it [as JSON](reading-data.md#errors) with its details |
| Few calls | One call returns [related rows](reading-data.md#query_entities) too, such as customers with their invoices. The server reads them together, not one customer at a time |
| The same rules as direct calls | Sign-in, read and write access, limits, optimistic locking and the [audit line](audit.md) apply to every call a program makes |
| A server that leaves the program to the client | The server lists its named tools and has no Code Mode of its own ([decision S48](../design/decisions.md#s48-code-mode-runs-in-the-client-not-in-the-server)). Cloudflare's portals, for example, [don't support](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/) a server that has its own |

## What it saves

We measured four tasks on the [Chinook sample](../samples/chinook/README.md) (59 customers, 412 invoices, 2,240 invoice
lines), with direct calls and with a program.

| Task | Direct calls | Tokens | Calls in the program | Tokens | Saved |
|---|--:|--:|--:|--:|--:|
| [Which customers bought nothing in 2025?](#find-customers-who-stopped-buying) | 2 | 3,074 | 1 | 290 | 91% |
| [Does every invoice's total match its lines?](#check-every-invoice) | 5 | 40,873 | 5 | 171 | 99.6% |
| [Make a playlist of the 20 longest jazz tracks](#make-a-playlist) | 22 | 2,470 | 22 | 178 | 93% |
| Top five countries by sales in 2025, one report | 1 | 181 | 1 | 151 | 17% |

The tokens are what each task adds to the conversation: the calls and their results, or the program and what it returns.
The saving is larger in practice when direct calls take many turns, because the model reads the conversation again on
each one. The playlist takes 22 calls one after another, and one program.

**The tool descriptions cost more.** A client that gives the model all the typed functions at the start spends more
tokens there:

| Chinook server | Tool definitions, direct | Typed functions, all at once | Extra |
|---|--:|--:|--:|
| Read-only, 15 tools | 2,415 | 4,789 | 2,374 |
| With its write tools, 30 tools | 5,679 | 10,077 | 4,398 |

So one short question costs more in such a client, and the invoice check pays for the extra nine times over. A client
that looks up only the functions it needs, such as goose or a Cloudflare portal, avoids most of this cost.

*How we measured, on 2026-12-23: a 0.2.0 development build over HTTP, with programs we wrote ourselves. Tokens were
counted with OpenAI's `o200k_base` tokenizer; Claude and other models count somewhat differently. The typed functions are
what Cloudflare's `@cloudflare/codemode` 0.5 generates. For direct calls we used the cheapest calls we found that answer
the question, and left out the model's own reasoning and answer. A model may write longer programs, or need a second try.*

## Examples

These are the programs we measured. `codemode` is the name Cloudflare gives the tools. Other clients use their own, such
as `tools.chinook` in OpenCode for a server configured as `chinook`.

### Find customers who stopped buying

*"Which customers bought nothing in 2025?"* The program reads every customer with their invoice dates in one call, and
returns 13 lines.

```javascript
async () => {
  const { items } = await codemode.query_entities({
    entity: "Customer",
    select: ["id", "firstName", "lastName", "email", "invoices.invoiceDate"],
    pageSize: 100
  });
  return items
    .filter(c => !c.invoices.some(i => i.invoiceDate.startsWith("2025")))
    .map(c => `${c.id} ${c.firstName} ${c.lastName} <${c.email}>`);
}
```

### Check every invoice

*"Does every invoice's total match its lines?"* The program follows `nextCursor` through five pages, adds up in cents,
and returns `{"checked":412,"wrong":[]}`. With direct calls, the model would read every line and do the sums itself.

```javascript
async () => {
  const wrong = [];
  let checked = 0, cursor;
  do {
    const page = await codemode.query_entities({
      entity: "Invoice",
      select: ["id", "total", "lines.unitPrice", "lines.quantity"],
      pageSize: 100,
      ...(cursor && { cursor })
    });
    for (const invoice of page.items) {
      const cents = invoice.lines.reduce(
        (sum, line) => sum + Math.round(Number(line.unitPrice) * 100) * line.quantity, 0);
      if (cents !== Math.round(Number(invoice.total) * 100)) wrong.push(invoice.id);
      checked++;
    }
    cursor = page.nextCursor;
  } while (cursor);
  return { checked, wrong };
}
```

### Make a playlist

*"Make a playlist of our 20 longest jazz tracks."* Each write passes the version that the one before it returned, so
[optimistic locking](writes-and-locking.md) works as it does with direct calls. If someone else changes the playlist
meanwhile, the call fails with `CONFLICT`, the program stops, and the agent sees why. The tracks added before that stay.

```javascript
async () => {
  const { items } = await codemode.query_entities({
    entity: "Track",
    filter: { path: "genre.name", op: "eq", value: "Jazz" },
    select: ["id", "name"],
    orderBy: [{ by: "milliseconds", dir: "desc" }],
    pageSize: 20
  });
  const { item: playlist } = await codemode.create_playlist({ name: "Long jazz" });
  let version = playlist.version;
  for (const track of items) {
    const added = await codemode.add_playlist_track({
      playlistId: playlist.id, trackId: track.id, playlistVersion: version
    });
    version = added.locked.version;
  }
  return { playlist: playlist.id, tracks: items.length };
}
```

## Writing good programs

The server tells the agent the first two of these in its instructions:

- **Ask for related rows in the same call**, as the first two examples do. A program that calls once per customer is
  slower, and in parallel it can fill the connection pool: 59 calls at once on Chinook got
  [`BUSY`](connections-and-monitoring.md#busy) for 39 of them.
- **Make few calls at once** when they can't be combined. The server's instructions say how many, which
  depends on its connection pool. Wait before retrying after `BUSY`.
- **Prefer reports for totals.** The database adds up faster than the program, and the result is already small.
- **Never retry a `CONFLICT` in the program.** Return it, so the agent can compare and ask
  ([When a write conflicts](writes-and-locking.md#when-a-write-conflicts)).
- **Return only what the answer needs**, not the rows it was worked out from.

## Clients

| Client | How to turn it on | Tried with Persidom MCP |
|---|---|---|
| [OpenCode](https://opencode.ai) | In version 1.19.6, start it with `OPENCODE_EXPERIMENTAL_CODE_MODE=true` | Yes, with Chinook over HTTP: paging, a report and a caught error in one program. The program was ours, not a model's |
| Cloudflare's [`@cloudflare/codemode`](https://developers.cloudflare.com/agents/tools/codemode/) | In your Cloudflare agent | In part: its generator gives all 30 Chinook tools a typed result. Not run on Cloudflare |
| [Cloudflare MCP server portals](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/) | Add `?codemode=search_and_execute` to the portal's URL, unless its policy forbids it | Not yet |
| [Claude Code](https://code.claude.com/docs/en/code-mode) | Start it in a terminal with `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` (experimental) | Not yet |
| [goose](https://goose-docs.ai/docs/guides/managing-tools/code-mode) | Enable its Code Mode extension | Not yet |

For OpenCode, add the server to `opencode.json`:

```json
{ "mcp": { "chinook": { "type": "remote", "url": "http://localhost:8080/mcp", "oauth": false } } }
```

`"oauth": false` is for a server on your own machine started with `--no-auth`; leave it out for a hosted one.

## When to use direct calls

Direct calls are simpler for short questions that one report or named query answers, and for a change the user should
confirm step by step. If agents often write the same program, make it a [named query or report](queries-and-reports.md)
instead: every client can then get the answer in one call.
