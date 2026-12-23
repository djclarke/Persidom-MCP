# Security policy

Persidom MCP is an incubator project, independent and not an official Eclipse Foundation or EclipseLink project. It
has no support contract, but security reports are read first.

## Report a vulnerability

**Please don't open a public issue.** Report it privately with
[Report a vulnerability](https://github.com/djclarke/Persidom-MCP/security/advisories/new) (repository page →
**Security** → **Report a vulnerability**). Only you and the maintainers see the report. You need a GitHub account.

Please include:

- the release you use, and how it runs: stdio,
  HTTP with OAuth, a desktop bundle, or inside a Spring Boot application;
- what an attacker needs, and what they get;
- the steps, or a small definition and request that show it. Leave out real passwords, tokens and data.

We aim to answer within 7 days, to agree with you on when to publish, and to credit you in the advisory unless you
prefer otherwise. Fixes are announced as a
[security advisory](https://github.com/djclarke/Persidom-MCP/security/advisories) and in the release notes.

## Supported versions

| Version | Security fixes |
|---|---|
| The [latest final release](https://github.com/djclarke/Persidom-MCP/releases/latest) | Yes, in a new release |
| Older releases, and pre-releases (`-alpha`, `-beta`, `-rc`) | No: move to the latest release |

## What counts

Reports about the runtime, the skills and their scripts, the release files and the build are welcome. Examples: a
caller who reads or writes something the definition doesn't allow, sign-in that can be bypassed, a hidden or masked
column that shows, SQL injection, or a secret in a log or an error.

These work as documented, and are not vulnerabilities:

- `--no-auth` serves without sign-in, on one machine only
  ([Remote HTTP with OAuth](docs/remote-http-oauth.md#configuration)).
- Every caller who may read can read all that the server's database account can read through the definition. Row
  filters for each caller are planned.
- The samples use fixed passwords. They are for trying things out on your own computer.

## Libraries in the runtime

The runtime JAR contains third-party libraries. Each release after `0.2.0-alpha.1` lists them in an SBOM, and has
signed build provenance
([Check where a download was built](docs/getting-started.md#check-where-a-download-was-built)). The project checks them
for known vulnerabilities every week, and says which ones don't affect the runtime, and why, in a
[VEX file](docs/getting-started.md#see-which-libraries-are-in-the-jar) that scanners can read. If a scanner reports one
that isn't there, first see whether a newer release has the fixed library. If not, open an ordinary issue with the CVE
and the scanner's output, because it is public already. If you can show that it can be exploited through Persidom MCP,
report it privately, as above.
