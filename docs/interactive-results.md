# Interactive results

In a client that supports [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview), the results of queries
and reports open as an interactive view in the conversation: a table you can page and sort, or a chart. Every
generated server has it, with nothing to add to the definition.

![Sales by year as a line chart and sales by country as a bar chart, from the Chinook sample](media/results-chart.png)

MCP Apps is an open extension of MCP, and any client can support it. Claude, ChatGPT, VS Code (GitHub Copilot), Cursor
and Goose say they do. We have tried the view in Claude Desktop (2026-12-21) and in the
[ChatGPT desktop app](connecting-clients.md#chatgpt-and-codex) (2026-12-23), both on a Mac, but not yet in the others.
In a client that doesn't, nothing changes: every tool returns the same text and JSON
to the agent either way.

The Eclipse Theia IDE doesn't show the view yet (as of 1.78). What Theia calls MCP apps is an HTML page inside a tool's
text result, not the views that the MCP Apps extension links to a tool. The agent in Theia still answers from the same data.

## What you see

| Tool | View |
|---|---|
| `report_<name>` | A chart when the columns allow one, with a switch to the table |
| `query_<name>`, `query_entities` | A table |

**The table** lays out numbers, dates and to-one references (`customer.lastName` is a column). A collection, such as an
invoice's lines, shows its size: click it to open the lines under the row. **Previous** and **Next** page through the
result. Click a column heading to sort: `query_entities` sorts the whole result in the database, while a report or
named query keeps the order its definition gives it, so there a click sorts only the rows on the page.

![Invoices in a table, with one invoice's lines open](media/results-table.png)

**The chart** is a bar chart, or a line chart when each row is a year, month or date. Pick another number column or
chart type above it. A pie is offered for up to six rows. Bars show the first 25 rows of the page, and the table has
them all.

## Choosing the chart

The view picks the label and the numbers from the report's columns. When it picks badly, say so with an `mcp.chart` hint
on the named query:

```xml
<hint name="mcp.chart" value="bar x=lastName y=totalSales,invoiceCount"/>
```

The first word is `bar`, `line`, `pie` or `none` (table only). `x` is the label column and `y` the number columns, with
the one to show first in front. Both are optional. A column the report doesn't have, or a `y` that isn't a number, stops
the server at startup and fails `--validate`.

## Data and access

- **The view reads data only through the server's tools.** Paging and sorting call the same tool again through the
  client, so the caller's access, the limits and the [audit log](audit.md) apply as they do to the agent's calls.
- **Nothing leaves through the view.** It is one page inside the runtime JAR, with no outside scripts, fonts or
  images. The server asks the client for no network access, and the page blocks it as well.
- **It only reads.** The view never calls a write tool.
- **The agent knows what you are looking at.** After you page or sort, the view tells the client which call it made, in
  clients that accept it, so "tell me about the third one" means the row on your screen.

## Turning it off

```yaml
tools:
  views: false
```

The server then serves no view and doesn't mention the extension.

## Not built yet

A view for one record, a history timeline, and a form for writes are on the
[roadmap](../design/roadmap.md#interactive-results-mcp-apps).
