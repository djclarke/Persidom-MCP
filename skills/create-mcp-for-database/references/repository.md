# Step 0. The machine, the hosting choice and the repository

**a. Check the machine.** Run `java -jar $JAR check`. It reports Java 21 or later, git, Maven, and the optional `gh` and `glab`, and for anything missing it says how to get it on the user's platform. Pass those hints on; install nothing yourself unless the user asks. If `java -jar` fails with `UnsupportedClassVersionError` or "command not found", you used another `java` than the one the script named. Git and Maven are needed only for the repository and its build; a user who just wants to try the skill can go on without them, in a plain folder, and skip the commit steps.

**b. How will people reach the server? Ask once, and recommend hosting it,** when the user wants others to use it or says the server is ready, not before the first answer. To try it themselves, they get the direct configuration without a question. "I recommend a hosted server: one server that people's MCP clients call over HTTPS and sign in to with OAuth, so nobody else needs access to the database or its password. You can try it on this machine first, in Docker. Or, to start simply, the server can run directly on your own computer, connected straight to the database, and be hosted later. If a Spring Boot application already runs on this database, it can host the server itself. Which do you want?"

- **Hosted, as its own server** (recommended, and the answer when the user has no preference): carry on. Everything below applies, and step 9 sets up OAuth, the container image's files and the local Docker test. It needs an OAuth identity provider in production (the one the organization already uses, such as Entra ID, Okta or Keycloak); the local test brings its own Keycloak, so the user needs none to begin.
- **Direct, on the user's own computer** (the fallback): when the user wants to start that way, has no Docker or no place to host it, or is the only one who will use it. Don't argue for hosting again after they choose. Everything below applies; step 9 has the direct ending. The same definition can be hosted later: `repo hosted` adds what is missing and changes nothing else.
- **Hosted inside a Spring Boot application:** suggest it when a team already runs one on this database, and follow `references/spring-boot.md`, which changes steps 0c, 1, 5b, 8 and 9.

**c. The repository.** Don't ask: use the git repository you are in, at `mcp/<name>`, or a plain folder when you are in none. The opening message says which, and the user can name another. Then:

- **An existing repository** (a local checkout, or a URL that git clones with the user's own credentials): `java -jar $JAR repo start --repo <dir or url> --path mcp/<name>`. It refuses uncommitted changes (except on the definition's own branch, see e), a path holding other files, and a repository with no commits, and switches to the branch `persidom/<name>` (or `--branch`); it never works on the default branch. Never stash or discard the user's changes. If those are why it refuses a new definition, work in a plain folder and say so; explain any other refusal and let the user fix it. To continue a definition later, run the same command (see e).
- **A new repository,** when the user wants one: if `check` shows `gh` (GitHub) or `glab` (GitLab) signed in, offer to create it: "Shall I create a private repository `<name>` on GitHub with your gh sign-in?" Only after a yes: `java -jar $JAR repo create <name>` (`--host gitlab` for glab; `--public` only if the user asks), then `repo start` on the clone it names. Otherwise, or in a cloud session without the user's sign-in, ask the user to create an empty repository with a README on their host, then use it as above.
- **No repository:** work in a plain folder; skip every `repo commit`, and suggest committing the folder once, at the end.

In a repository, `init --out` is the definition folder `repo start` printed.

**d. Committing a step.** After each step the user accepts (`init`, a group of `edit`s, the kinds, tenancy, each query, report or write, with its test), commit it. `repo commit` validates the definition and runs its tests, and refuses a step that fails either:

```sh
java -jar $JAR repo commit --definition <dir> --step kinds --subject "Country and Currency are reference data" --body "Asked: can countries or currencies change while the server runs?
Answer: only with a release.
Applied: edit set-kind Country,Currency reference
Checked: --validate passed"
```

The subject is `<change>`, and the command puts `<step>: ` in front (at most 72 characters in all). Steps: `init`, `edit`, `kinds`, `tenancy`, `queries`, `reports`, `writes`, `history`, `tests`, `build`, `ci`, `runtime`. The body has `Asked` and `Answer` for each question (in the user's words where they gave reasons, or `Answer: accepted the default`), `Left at default, not asked` for what you chose without a question, `Applied` with the commands or files, and `Checked` with what you ran. Never put data values beyond the example the user already saw, and never a secret. The command adds the `Skill-Step`, `Runtime` and `Definition-Fingerprint` trailers; add the user's co-author trailer with `--trailer` only if they want one. The first commit writes a `.gitignore` in the definition folder (driver JARs, local secret files, build output). If the command says nothing changed, there is nothing to commit; if it says the definition does not pass `--validate`, fix that first.
