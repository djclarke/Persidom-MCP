# Jakarta agent: a Jakarta Agentic AI workflow on your database

This sample is a Java agent written with [Jakarta Agentic AI](https://jakarta.ee/specifications/agentic-ai/1.0/),
the Jakarta EE API for agents, whose only way to the data is [Persidom MCP](../../README.md). An order becomes
overdue, the agent checks with the database that it still is, lets a model decide what else to look up, and writes
a brief for the account manager. The application has no SQL, no JDBC driver and no mappings of its own: it reads
entities, named queries and reports that the server definition publishes, with the business rules that go with them.

Everything runs on your own machine: PostgreSQL, the Persidom MCP server over HTTP, the agent as a WAR on
[Payara Micro](https://github.com/payara/Payara), and a local model in [Ollama](https://ollama.com).
The database and the server definition are the [event agent sample](../event-agent/README.md)'s, used as they are.

Persidom MCP is an [incubator project](../../README.md#status): independent, and not an official Eclipse
Foundation or EclipseLink project. Jakarta Agentic AI 1.0 is not final either, so this sample will change with it
(see [The state of the standard](#the-state-of-the-standard)).

| Folder or file | What it is |
|---|---|
| [demo.sh](demo.sh) | The demo in one command: builds what is missing, rebuilds the database, starts the server and the agent, plays the story |
| [agent/](agent) | The agent, a Jakarta EE web application: the workflow ([OverdueOrderAgent.java](agent/src/main/java/io/github/djclarke/persidom/sample/jakarta/OverdueOrderAgent.java)), its MCP client ([PersidomMcp.java](agent/src/main/java/io/github/djclarke/persidom/sample/jakarta/PersidomMcp.java)) and the endpoint that starts it ([OverdueResource.java](agent/src/main/java/io/github/djclarke/persidom/sample/jakarta/OverdueResource.java)) |
| [agent.properties](agent.properties) | Which model, and where the Persidom MCP server is |
| [Modelfile](Modelfile) | The local model as the agent uses it |
| [../event-agent/db](../event-agent/db), [../event-agent/definition](../event-agent/definition) | The PostgreSQL database and the Persidom MCP server definition, shared with the event agent sample |
| [NOTICE.md](NOTICE.md) | Third-party material the sample downloads (the model, Payara Micro, the driver, the agent's libraries) |

## Quick start (macOS)

You need Java 21, Maven, PostgreSQL and Ollama:

```sh
brew install openjdk@21 maven postgresql@17 ollama
brew services start postgresql@17
brew services start ollama
```

Then, from this folder:

```sh
./demo.sh
```

The first run builds the server and the agent, downloads Payara Micro (about 105 MB), the PostgreSQL JDBC driver
and the model (about 5 GB for `qwen2.5:7b`, once), and creates the `order_watch` database. Then it starts the
server on port 8091 and the agent on port 8090, tells the agent about order 1106 twice, and stops both.

To try other orders, leave both running:

```sh
./demo.sh --serve
```

and post from a second terminal. `today` is there so that the made-up data, which ends in October 2026, gives the
same answer on any day:

```sh
curl -X POST "localhost:8090/orders/1106/overdue?today=2026-10-17"   # overdue: a brief
curl -X POST "localhost:8090/orders/1106/overdue?today=2026-10-15"   # not overdue yet: no brief, no model
curl -X POST "localhost:8090/orders/1108/overdue?today=2026-10-20"   # another customer's order
```

Each brief is the response, and a file in `target/outbox/`.

## The workflow

Jakarta Agentic AI describes an agent as a workflow: a trigger, then decisions and actions in a fixed order, then an
outcome. The container runs the phases and passes each one what the earlier ones returned. Here:

| Phase | In [OverdueOrderAgent.java](agent/src/main/java/io/github/djclarke/persidom/sample/jakarta/OverdueOrderAgent.java) | Who does the work |
|---|---|---|
| `@Trigger` | `orderOverdue`: an `OrderOverdue` event, fired by the HTTP endpoint | The order system, a scheduler or the [event agent](../event-agent/README.md)'s watcher, by posting the order's id |
| `@Decision` | `stillOverdue`: reads the order, and asks the server's `overdue_orders` query whether it is overdue on that date. If not, the workflow ends | The database, through Persidom MCP. No model, so no tokens and no doubt |
| `@Action` | `investigate`: the model is given the server's instructions and its read tools, and picks one call at a time until it has what the brief needs | The model chooses; Persidom MCP answers |
| `@Action` | `writeBrief`: the model writes the brief from what those calls returned | The model |
| `@Outcome` | `deliver`: the brief goes to a file, with the list of tool calls behind it | Plain Java |

```java
@Decision(order = 1)
public Order stillOverdue(OrderOverdue event) {
    List<Order> found = persidom.query("order_details", Map.of("orderId", event.orderId()), Order.class);
    if (found.isEmpty()) {
        return null;
    }
    Order order = found.getFirst();
    boolean overdue = persidom.query("overdue_orders",
                    Map.of("asOf", event.today().toString(), "customerId", order.customer().id()), Order.class)
            .stream().anyMatch(o -> o.id() == order.id());
    return overdue ? order : null;
}
```

Three things in the design are worth copying:

- **The rule lives in one place.** What "overdue" means (still open, promised date passed, and an order due today
  is not overdue yet) is the `overdue_orders` query in the [server definition](../event-agent/definition). The
  agent asks; it does not repeat the rule in Java or in a prompt.
- **The entities arrive as objects.** `order_details` returns an order with its customer, lines and products as one
  JSON document, which JSON Binding turns into the [Order](agent/src/main/java/io/github/djclarke/persidom/sample/jakarta/Order.java)
  record. The persistent domain is defined once, in the server, and the agent sees only the part it needs.
- **The agent can only read.** It is given the tools that the server marks as read-only, and the server itself is
  read-only by definition, so the agent reports and a person decides.

### What the standard does not have yet

Jakarta Agentic AI 1.0 gives the agent a model (`LargeLanguageModel`) and a workflow. It has no tool calling and
no MCP. So the loop in `investigate` is the sample's own: it asks the model for one JSON object naming a tool and
its arguments, calls that tool with the [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) over
streamable HTTP, and adds the result to the conversation, for at most eight replies. When the standard gains tool
calling, that method is what it would replace.

## A recorded run

This is `./demo.sh` on 2026-12-26 on a 4-core Linux machine with no GPU, with `qwen2.5:7b` in Ollama 0.40.26,
Payara Micro 7.2026.12, PostgreSQL 16.16 and Java 21. With nothing to build, the first request took under two
seconds and the second 4 minutes 11 seconds, nearly all of it the model: 1 minute 42 seconds for its first reply,
which reads the instructions and all ten tools, 13 to 25 seconds for each of the next three, and a minute and a
half for the last two, which end the lookups and write the brief. A laptop with a GPU or Apple silicon is several
times faster.

```
==> 1. 2026-10-15: is order 1106 overdue? It is promised for the 16th
Order 1106 is not overdue on 2026-10-15. No brief was written, and the model was not called.

==> 2. 2026-10-17: order 1106 is overdue. The model chooses what to look up (a minute or more on a laptop)
# Order 1106 is overdue (2026-10-17)

# Brief for Account Manager: Lakeshore Robotics

## What Happened and Why it Matters
Order 1106, valued at $2,848.00, is overdue. This matters as it impacts customer satisfaction and potential future business.

## Facts
- **Order Details**: Placed on 2026-10-09, promised by 2026-10-16, value: $2,848.00.
- **Late Orders**: Lakeshore Robotics has 3 late orders since June 1, 2026.
- **Overdue Orders**: Order 1106 is overdue.
- **Cancelled Orders**: 1 cancelled order for Lakeshore Robotics.

## Suggested Next Step
Follow up with Lakeshore Robotics to understand the delay and ensure timely delivery of Order 1106.

## What the agent looked up

- `report_order_value` `{"orderId":1106}`
- `report_late_orders` `{"fromDate":"2026-06-01","toDate":"2026-10-17","asOf":"2026-10-17"}`
- `query_cancelled_orders` `{}`
- `query_order_details` `{"orderId":1106}`
```

Every figure in the brief is right, checked against the database: the order is worth 2,848.00, Lakeshore Robotics
has three late orders in that period and one cancelled order (1010), and 1106 is its only overdue order.

### What the model got wrong

A small local model follows most of a prompt, not all of it. In this run:

- **It did not look up the customer's other overdue orders**, the fourth thing it was asked for. "Order 1106 is
  overdue" is true, and happens to be the whole answer, but the model did not check. The brief was told to write
  "not looked up" for a fact with no tool call behind it, and did not.
- **It read the order again**, although it was given the order and told not to.
- **It listed every customer's cancelled orders** and picked out Lakeshore's, rather than passing `customerId`. It
  picked correctly, from six rows. On a larger table it would not see them all.
- **It added a title**, so the file has two.

The first run of this sample, with looser prompts, was worse: it said "no cancelled orders" without calling the
tool, and suggested a payment plan, which nothing in the data supports. Naming what to look up, and forbidding
claims that no tool call backs, fixed both. So the lesson of the [event agent sample](../event-agent/README.md#what-earlier-runs-got-wrong)
stands here too: give the model queries and reports that return the figure it needs, keep the list of tool calls
with every brief so a person can check it, and expect a larger model to follow the prompt more closely.

## The model

`agent.properties` names the model, in the settings of Payara's Jakarta Agentic AI implementation, which supports
Ollama, Anthropic and Google Vertex AI:

```properties
payara.agentic.llm.provider=ollama
payara.agentic.llm.model=order-agent
payara.agentic.llm.ollama.base-url=http://localhost:11434
```

`order-agent` is `qwen2.5:7b` with a larger context and temperature 0, made from the [Modelfile](Modelfile) by
`demo.sh`. The standard has no settings for these yet, and Payara sends none to Ollama, so they are set on the
model.

Two limits decided the choice of model:

- **Payara waits two minutes for each reply**, and the limit is not a setting. On a machine without a GPU, the first
  reply in the run above took 1 minute 42 seconds. When a reply takes longer, the endpoint answers 503 with
  "the model did not answer", and no brief is written.
- **A model that reasons before it answers is too slow for that limit on a CPU.** `qwen3:8b`, which the other agent
  samples use, timed out twice here, and its reasoning cannot be turned off from the application.

**Claude or another hosted model.** Set the provider and the model, and give the key in the environment. This
route is not tried in this sample:

```sh
# agent.properties: payara.agentic.llm.provider=anthropic, payara.agentic.llm.model=<a Claude model>
AGENT_SKIP_OLLAMA=1 ANTHROPIC_API_KEY=... ./demo.sh
```

## A hosted Persidom MCP server

`demo.sh` starts the server with `--no-auth`, which is for one machine: it listens on 127.0.0.1 only. A hosted
server requires OAuth ([Remote HTTP and OAuth](../../docs/remote-http-oauth.md)). The agent then needs the server's
`https://` address in `persidom.mcp.url`, and an access token in the `PERSIDOM_MCP_TOKEN` environment variable,
which it sends as a bearer token. The sample does not fetch or refresh a token, and this route is not tried here.

## The state of the standard

- **The API is a release candidate.** `jakarta.agentic-ai:jakarta.agentic-ai-api` 1.0.0-RC1 was published on
  2026-12-22. The sample compiles against 1.0.0-M1, which is what Payara Micro 7.2026.12 implements. Between the
  two, the annotation for handling exceptions was renamed (`@HandleException` to `@OnException`); this sample does
  not use it.
- **Payara Micro is the runtime because it is the one with a release.** [Eclipse Conatia](https://github.com/eclipse-ee4j/conatia),
  the implementation for GlassFish, had no release on 2026-12-26 and is not tried here. The agent's code uses only
  the standard API, CDI, Jakarta REST, JSON Binding and MicroProfile Config, so moving it should need only the
  model's settings changed.

## Running the parts by hand

```sh
./demo.sh --prepare     # build, download and set up everything, start nothing

# The Persidom MCP server over HTTP, for this machine only
export ORDERS_DB_PASSWORD=orders
java -jar ../../target/persidom-mcp-server-*.jar --definition ../event-agent/definition --drivers target/drivers \
  --transport http --no-auth --port 8091

# The agent, in a second terminal
java -jar target/payara/payara-micro.jar --nocluster --port 8090 --contextroot / \
  --systemproperties agent.properties --deploy agent/target/jakarta-agent.war
```

The agent project's tests (`cd agent && mvn test`) run each phase of the workflow with a scripted model and canned
tool results. After `./demo.sh --prepare`, `JAKARTA_AGENT_IT=1 mvn verify` there also runs the whole sample as it is
deployed: the WAR on Payara Micro, the real server over HTTP and the PostgreSQL database, with a scripted model
answering on Ollama's API.

## The data

The made-up order data, its two accounts and the definition's queries and reports are described in the event agent
sample's README, under [The data](../event-agent/README.md#the-data). This sample only reads, as `mcp_orders`.

## Sources and licences

The sample's files are EPL-2.0 OR BSD-3-Clause. What it downloads when you run it (the model, Payara Micro, the
PostgreSQL driver and the agent's libraries) is listed in [NOTICE.md](NOTICE.md).
