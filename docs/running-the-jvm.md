# Running the JVM

Persidom MCP runs on a Java virtual machine (Java 21 or later, see [Tested Java versions](#tested-java-versions)).
Most servers need no tuning: the desktop bundle and
the container image start with JVM options chosen from the first [load test](load-testing.md), and the bundled JAR
runs on the JVM's own defaults. This page explains those defaults, how much heap a server needs, which garbage
collector fits, and how to change the options.

## Tested Java versions

| Java version | Tested | Use it for |
|---|---|---|
| 21 (LTS) | Every change and every release | The minimum, and the runtime that the desktop bundle and the container image bundle (Eclipse Temurin JRE 21) |
| 25 (LTS) | Every change and every release | Any server. A release isn't drafted unless it passes on 25 |
| The latest release after 25 (for example 27) | Every change on `main`, advisory | Trying a new Java release early. A failure there is opened as an issue but doesn't block a release |

All tests run on [Eclipse Temurin](https://adoptium.net). Each release's notes name the versions it was tested on.
The runtime JAR is compiled for Java 21, so the same JAR runs on each of them: pick the Java version on the machine,
or with `package --jdk` or `--runtime` ([Packaging](packaging.md)), and nothing else changes. Other vendors' builds of
the same Java versions should work as well, but aren't tested.

The minimum stays Java 21 until a new major version of Persidom MCP. Choosing the bundled runtime's version
(`package --java 25`) and moving the default to Java 25 are on the
[roadmap](https://github.com/djclarke/Persidom-MCP/blob/main/design/roadmap.md#java-versions) (V2, V4).

## The defaults

| Form | JVM options | Why |
|---|---|---|
| Desktop bundle (`.mcpb`) | `-Xmx256m -XX:+UseSerialGC` | One person and a pool of 4 calls. A capped heap keeps the server small on a laptop, and the Serial collector has the smallest footprint. |
| Container image | `-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError` | The container runs only the server, so the heap may take three quarters of its memory instead of the JVM's usual quarter. A server that runs out of memory stops, and the orchestrator starts a fresh one. |
| Bundled JAR, runtime JAR | None: the JVM's own defaults | They run on the machine's `java`, which `package` doesn't launch. The JVM takes a quarter of the machine's memory as its maximum heap, and picks G1 or Serial by itself. |

`package` prints the options it used (`jvm:` in its output) and records them in the package's `package.json`, under
`jvm`, with `"source": "default"` or `"--jvm-options"`. See [Packaging](packaging.md).

None of the defaults writes a heap dump. See [Heap dumps](#heap-dumps).

## How much heap

What the server keeps between calls is small: the mappings, the metadata of each entity, and the shared cache of
[`reference` entities](entity-kinds.md). `external` and `writable` entities are never cached across calls. What
grows with load is the calls in flight: each one holds the rows it read and the JSON it builds from them.

A rough rule for the heap still in use after a collection (the live heap):

> about 70 MB + (`connection.pool.max` × 4 × `limits.maxResultBytes`) + the `reference` cache

- **70 MB** is what the AdventureWorks sample (about 70 entities) held at low load. A small definition needs less.
- **`connection.pool.max`** bounds the calls at the database at once ([Connection pool](connections-and-monitoring.md#connection-pool)).
- **`limits.maxResultBytes`** (default 1 MB) caps the JSON one call returns. While the result is built, its entities
  and its JSON take a few times that; 4 is an estimate, not a measurement.
- **The `reference` cache** is about the size of the rows it holds: a few thousand short rows are a few MB. Its
  `size` and `type` in the entity's mapping file bound it ([Tuning the settings](entity-kinds.md#tuning-the-settings)).

Give the JVM a maximum heap of **two to three times the live heap**, so the collector has room to work without
running often.

For the HTTP defaults (`pool.max` 10) the rule gives 70 + 40 = 110 MB live. The load test measured:

| Load on the AdventureWorks HTTP sample | Live heap after GC, mean (max) | Longest GC pause |
|---|---:|---:|
| Up to 500 calls per second, cloud machine, 4 shared CPUs | 66 to 69 MB (81 MB) | 10.5 ms |
| 750 calls per second, same machine | 112 MB (117 MB) | 16 ms |
| 2,500 calls per second, Mac with 8 CPUs for the containers | 155 MB (234 MB) | 14 ms |
| Past the limit, thousands of calls queued | 217 MB (256 MB) cloud, 364 MB (623 MB) Mac | 22 to 39 ms |

So a heap of 256 MB holds a server below its limit with room to spare, and the image's default of 75% of a
512 MB container (384 MB) fits a busy HTTP server. Past its limit a server queues calls inside the HTTP server before
they reach the pool, and the queue takes heap too. Until that queue is bounded (roadmap M14), give a server that can
be pushed past its limit 512 MB of heap or more, which is a container of about 768 MB.

Each call also allocated 200 to 800 KB that the next collection freed: more as the load rose, and more as the results
grew. That is work for the collector, not heap to reserve.

**The rest of the process.** Besides the heap, the JVM needs memory for its classes (metaspace), compiled code,
thread stacks and buffers: about 85 MB for the small `sales-db` sample over stdio, and more over HTTP, with Jetty's
threads and more code compiled under load. That is why the image's default leaves a quarter of the container's memory
outside the heap. Don't set `MaxRAMPercentage` above 80.

**The desktop bundle** serves one agent with `pool.max` 4: 70 + 16 MB plus the `reference` cache, well inside 256 MB.
A definition with a large `reference` cache, or a larger `maxResultBytes`, may need `-Xmx512m`.

## Which garbage collector

- **G1**, the JVM's default on a machine with 2 or more CPUs and 1,792 MB or more of memory. Use it for an HTTP
  server. Its pauses in the load test were 22 ms at most.
- **Serial**, which the JVM picks by itself on 1 CPU or less memory. It is the smallest and has no threads of its
  own, which suits the desktop bundle and a small container. With heaps of a few hundred MB its pauses stay short.
- **ZGC** (`-XX:+UseZGC`) keeps pauses under a millisecond at any heap size, but uses more memory and CPU. Consider it
  only for heaps of several GB, which this server reaches only with very large results or a very large `reference`
  cache.

In a container the JVM chooses by the container's CPU and memory limits, not the host's: a container with 1 CPU or
under 1,792 MB runs Serial unless you name G1 (`-XX:+UseG1GC`).

## Setting options

**Any form, at run time: `JDK_JAVA_OPTIONS`.** The `java` launcher reads this environment variable and puts its
options ahead of the command line's. It prints `NOTE: Picked up JDK_JAVA_OPTIONS: ...` to standard error, which
doesn't disturb stdio, since MCP messages use standard output.

```sh
JDK_JAVA_OPTIONS="-Xmx512m" java -jar my-server-1.0.0.jar
```

For the bundled JAR in a client's config, put it in the server's `env`, or add the options to `args` ahead of `-jar`:

```json
{ "command": "java", "args": ["-Xmx256m", "-XX:+UseSerialGC", "-jar", "/path/to/my-server-1.0.0.jar"] }
```

**Container image: replace them at run time.** The image sets its defaults as `JDK_JAVA_OPTIONS`, so setting the
variable replaces all of them. Repeat the defaults you want to keep:

```sh
docker run -e JDK_JAVA_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -XX:+UseG1GC" ... my-server:1.0.0
```

**Desktop bundle and image: choose them when packaging.** `package --jvm-options "<options>"` replaces the form's
defaults, and `--jvm-options ""` runs on the JVM's own defaults:

```sh
java -jar persidom-mcp-server.jar package --definition my-server --as mcpb --target macos-aarch64 \
  --jvm-options "-Xmx512m -XX:+UseSerialGC"
```

A bundle's options are on its `java` command line, which the client runs, so a colleague changes them only with a
new package. Options that change what runs (`-jar`, `-cp`, `-m` and the like) are refused.

## Threads

Over HTTP, requests run on Eclipse Jetty's thread pool (up to 200 platform threads). Calls at the database are
bounded by `connection.pool.max`, not by threads: a call that finds every connection in use waits up to
`waitSeconds` and then gets [`BUSY`](connections-and-monitoring.md#busy). There is nothing to tune here. Virtual
threads wait for Java 25 as the default runtime (roadmap P12), since JDBC drivers pin them on Java 21.

## Heap dumps

A heap dump is a copy of everything in the heap: rows the server read, results it was building, and the connection
settings, including the database password. Treat it like a copy of the database.

None of the defaults writes one. If you need one to find a memory problem:

- Turn it on for that run only: `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=<folder>`.
- Write it to a folder only you can read, never a shared volume or a log folder that is shipped elsewhere.
- Analyse it on a machine with the same protection, for example with [Eclipse Memory Analyzer](https://eclipse.dev/mat/),
  and delete it afterwards.

## Watching the heap

- **GC log:** `-Xlog:gc,gc+init:stdout:utctime` (or `:file=gc.log:utctime`) logs each collection with its pause
  and the heap before and after. The [load harness](load-testing.md) reads that log and puts heap and pauses in its
  summary for each step.
- **While it runs:** `jcmd <pid> GC.heap_info` shows the heap now, and `-XX:NativeMemoryTracking=summary` with
  `jcmd <pid> VM.native_memory summary` shows the memory outside it. The server's own
  [metrics](connections-and-monitoring.md#metrics-with-opentelemetry) don't include JVM metrics yet.

If the live heap keeps growing at a steady load, it is a leak, not a sizing question: please
[report it](https://github.com/djclarke/Persidom-MCP/issues).
