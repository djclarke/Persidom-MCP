# Notices: Jakarta agent sample

The sample's own files are made available under the Eclipse Public License 2.0 or the BSD 3-Clause License,
EPL-2.0 OR BSD-3-Clause. Its database and server definition are the [event agent sample](../event-agent/NOTICE.md)'s,
whose order data is made up.

None of the material below is committed to this repository. `demo.sh` downloads the model through Ollama, and
Payara Micro and the PostgreSQL driver through Maven, and Maven downloads the agent's libraries, when you run the
sample.

| Material | How it is fetched | Licence | Source |
|---|---|---|---|
| Qwen2.5 7B model weights (`qwen2.5:7b`), by the Qwen team, Alibaba Cloud | `ollama create order-agent -f Modelfile`, run by `demo.sh`, which pulls the model if it is missing | Apache-2.0 | [ollama.com/library/qwen2.5](https://ollama.com/library/qwen2.5), [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) |
| Ollama | You install it (`brew install ollama`); the sample only calls it | MIT | [github.com/ollama/ollama](https://github.com/ollama/ollama) |
| PostgreSQL | You install it (`brew install postgresql@17`); the sample only connects to it | PostgreSQL License | [postgresql.org](https://www.postgresql.org) |
| PostgreSQL JDBC driver (pgjdbc) 42.7.15 | Maven (`dependency:copy`), run by `demo.sh` into `target/drivers/`; not bundled | BSD-2-Clause | [jdbc.postgresql.org](https://jdbc.postgresql.org) |
| Payara Micro Community 7.2026.12, which includes an implementation of Jakarta Agentic AI | Maven (`dependency:copy`), run by `demo.sh` into `target/payara/`; the agent runs on it and does not bundle it | CDDL-1.1 or GPL-2.0 with the Classpath Exception; its own third-party notices are in the JAR under `MICRO-INF/legal/` | [github.com/payara/Payara](https://github.com/payara/Payara) |
| MCP Java SDK 2.2.1 (`io.modelcontextprotocol.sdk:mcp`) and its dependencies | Maven, when `demo.sh` builds the agent; bundled into `agent/target/jakarta-agent.war` | MIT (the SDK) | [github.com/modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk) |
| Jakarta Agentic AI API 1.0.0-M1, Jakarta EE API 11.0.0, MicroProfile Config API 3.1 | Maven, to compile the agent; not bundled, the application server provides them | EPL-2.0; EPL-2.0 OR GPL-2.0 with the Classpath Exception; Apache-2.0 | [jakarta.ee/specifications/agentic-ai](https://jakarta.ee/specifications/agentic-ai/1.0/), [jakarta.ee](https://jakarta.ee), [microprofile.io](https://microprofile.io) |
| JUnit 6.1.3, Eclipse Yasson 3.0.5, Eclipse Parsson 1.1.9 | Maven, for the agent's tests only; not bundled | EPL-2.0; EPL-2.0 OR BSD-3-Clause; EPL-2.0 OR GPL-2.0 with the Classpath Exception | [junit.org](https://junit.org), [github.com/eclipse-ee4j/yasson](https://github.com/eclipse-ee4j/yasson), [github.com/eclipse-ee4j/parsson](https://github.com/eclipse-ee4j/parsson) |

If you point the agent at another model (`payara.agentic.llm.model`) or provider, that model's own licence and
terms apply.
