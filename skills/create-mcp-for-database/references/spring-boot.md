# Serving from inside a Spring Boot application

## Step 0b. Check that it fits

Suggest it when a team already runs one on this database. Find the application's folder and run `java -jar $JAR spring-boot --app <folder>`. It reads the build file, changes nothing, and says whether the application's Spring Boot version fits the starter, whether it is a servlet application, and whether it uses Spring Security. If it reports a `PROBLEM`, tell the user what to correct and stop, or go on with a server of its own. Never upgrade their Spring Boot yourself. If it can't find the version, ask the user. Then these steps differ, and the rest is the same:

- c: the definition goes in the application's repository, at `src/main/resources/mcp/<name>` (`repo start --repo <dir> --path src/main/resources/mcp/<name>`; in a multi-module build, inside the module that holds the application).
- 1: the connection is only for designing: a read-only account of the user's is right, and it is never used by the application. Skip anything about a production account or OAuth, and the server's own password in step 9.
- 5b and 8: the application probably maps and writes the same tables. Follow the notes there.
- 9: run `spring-boot` instead of `repo build-file` and `package`, and give clients the application's URL.

Leave the application's own entities, repositories, `persistence.xml` and JPA settings alone, in every step. Persidom maps the tables separately and shares only the `DataSource`.

## Step 5b. Entity kinds

**In a Spring Boot application**, the application itself is one of the "whom". A table it writes is `external`, never `reference`: the cache would not see the application's changes. Only a table that nobody changes while the application runs can be `reference`.

## Step 8. Writes

**In a Spring Boot application**, an entity the application also writes may be `writable` only when both use the same version column, or one side could overwrite the other. `java -jar $JAR spring-boot --definition <dir> --check` compares them: it reads the application's `@Entity` classes and their `@Version` attributes, and reports a `PROBLEM` for each mismatch (run it again once the write is enabled in step f). When it finds no `@Version`, ask the user: "Does your application check a version column when it saves a Customer? Which one?" If it has none, the entity stays read-only for agents, or the user adds `@Version` to their class; don't add it for them unless they ask. Only when the user confirms that the application checks that column in a way the source doesn't show, or never writes the table, pass `--checked <Entity>`. Always tell the user, before enabling a write: "Agents' changes go straight to the table. The validation and business rules in your services don't run on them." If a rule must run, express it in the write (`allowed`, `condition`) or leave the write out.

## Step 9. Finish

Not the build file of a server of its own but `java -jar $JAR spring-boot --definition <dir> --check`: show the user what it would change, and after a yes run it without `--check`. It adds `persidom-spring-boot-starter` to `pom.xml` and `persidom.definition` to `application.yml` or `application.properties`, records `target: spring-boot` in `persidom.yaml`, and moves the definition's `drivers/` out of the resources. For Gradle, or a configuration file with several documents, it prints what to add by hand; show it to the user and add it with them. Then ask the user to start the application and check the log line `Persidom MCP server '<name>' at /mcp`, and call one tool with them. Without Spring Security only the same machine is answered: if others will use it, show them "Who may call" in https://github.com/djclarke/persidom-spring-boot#who-may-call, and let them make that change to their own security. Commit with the command it prints (step `build`), offer to push as in `references/finish.md`, and give the client configuration for a server at a URL: `<the application's address>/mcp`.
