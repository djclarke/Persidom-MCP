# Spring Boot

A Spring Boot application can serve a Persidom MCP definition from inside itself, so that agents work with its data at
the application's own address. The `persidom-spring-boot-starter` does the work: the application adds one dependency
and one setting. It is a separate Apache-2.0 project,
[persidom-spring-boot](https://github.com/djclarke/persidom-spring-boot), new in 0.2.0, and its settings may still
change.

To *call* a Persidom server from a Spring application, see [Spring AI](connecting-clients.md#spring-ai) instead. For
other Java applications, see [Embedding a server](embedding.md), which the starter is built on. That page also helps
you [choose between a standalone and an embedded server](embedding.md#which-one-to-use).

The application can be one you already have, or a new one that only serves the definition, for teams that deploy, secure
and monitor their services as Spring Boot applications. The
[orders sample](https://github.com/djclarke/persidom-spring-boot/tree/main/samples/orders-app) is the second kind: the
starter, a database connection, sign-in through Keycloak and a definition, with a script that runs all of it.

## What you need

- Spring Boot 4.2 and Java 21, in a servlet application (Spring MVC, not WebFlux). Eclipse Jetty is the documented
  container, and Tomcat works too.
- A `DataSource`, which the application already has if it uses Spring Data or JDBC.
- A definition. [Generate one](building-a-definition.md) from the application's database.

## Add it with the command line

The `spring-boot` command makes the changes below for you, and checks what it can first. The
[design-time skill](building-a-definition.md#use-the-skill) asks where the server will run and uses the same command.
In the application's repository, with `persidom` standing for `java -jar persidom-mcp-server-<version>.jar`:

```sh
persidom spring-boot --app .                       # does the application fit? changes nothing
persidom init --url ... --out src/main/resources/mcp/orders --name orders ...
persidom spring-boot --definition src/main/resources/mcp/orders --check
persidom spring-boot --definition src/main/resources/mcp/orders
```

It checks:

- **the application**: its Spring Boot version, that it is a servlet application, and whether it uses Spring Security;
- **shared tables**: it finds your `@Entity` classes on the tables the definition maps. A `reference` entity on such a
  table is refused, and so is a write when your class uses another version column or none.

Then it adds the starter to `pom.xml` and `persidom.definition` to `application.yml` or `application.properties`,
records `target: spring-boot` in `persidom.yaml`, and moves the definition's `drivers/` folder to `.persidom/drivers`
beside the build file, ignored by git, so the JDBC driver isn't packed twice. Your own code is only read. For Gradle, or
an `application.yml` with several documents, it prints what to add by hand.

It reads the sources as text, so it can miss a mapping in XML or a version checked some other way. When it finds no
`@Version` on a class you know is safe, confirm it with `--checked <Entity>`.

## Add it by hand

Put the definition in the application's resources, for example `src/main/resources/mcp/orders/`, without its `drivers/`
folder. Then add the starter to `pom.xml`:

```xml
<dependency>
  <groupId>io.github.djclarke</groupId>
  <artifactId>persidom-spring-boot-starter</artifactId>
  <version>0.2.0-rc.1</version>
</dependency>
```

and name the definition in `application.yml`:

```yaml
persidom:
  definition: classpath:mcp/orders
```

The application now answers MCP clients at `/mcp`. The starter comes from
[Maven Central](https://central.sonatype.com/artifact/io.github.djclarke/persidom-spring-boot-starter), which lists its
versions: release candidates and final releases, from 0.2.0 on. For any other version,
[build it first](https://github.com/djclarke/persidom-spring-boot#build).

## What the application provides

| | Comes from |
|---|---|
| Database connections | The application's `DataSource`, or another one named in `persidom.data-source` |
| Sign-in | Spring Security. Writing needs the scope `<server name>:write`, as on the [standalone server](remote-http-oauth.md), and so do [grants per caller](remote-http-oauth.md#tools-and-entities-per-caller) |
| Address, TLS, container | The application |
| Health | A `persidom` indicator in Spring Boot Actuator |
| Everything else | The definition, unchanged |

The definition's own connection, issuer and audience are not used inside the application. Keep them if you also want to
run the definition with the [command line](building-a-definition.md), to change or test it.

Without Spring Security, only requests from the same machine are answered, and they can use every tool. That is for
development. The [starter's README](https://github.com/djclarke/persidom-spring-boot#who-may-call) shows how to add
sign-in, lists every setting, and covers tenants and a restricted database account.

## Beside the application's own JPA code

Persidom keeps its own EclipseLink session. Your entities, repositories and Hibernate settings don't change, and the
definition's mapping files describe the tables separately. For tables the application also writes:

- Keep the entity kind [`external`](entity-kinds.md), the default, never `reference`, whose cache would miss the
  application's changes.
- Allow agents to write to a table only when your entity's `@Version` field and the definition use the same version
  column. Then neither side can silently overwrite the other: the later one gets a
  [conflict](writes-and-locking.md).
- The validation and business logic in your services don't run on an agent's writes. If they must, leave the write out
  of the definition.
