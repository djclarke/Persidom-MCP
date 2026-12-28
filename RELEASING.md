# Releasing Persidom MCP (committers)

This is how a committer builds, rehearses and publishes a release of Persidom MCP. Contributors don't need it:
see [CONTRIBUTING.md](CONTRIBUTING.md).

Persidom MCP is an incubator project, independent and not an official Eclipse Foundation or EclipseLink project.
A version with a suffix (`0.1.0-alpha.6`) is a pre-release; one without (`0.1.0`) is a release, the repository's "Latest". The release notes open with "Pre-release of an incubator project" or "Release of an incubator project" to match, and keep the incubator warning either way.

## What a release is

A release is a **GitHub Release** on this repository, tagged `v<version>`, with these files attached:

| File | What it is |
|---|---|
| `persidom-mcp-server-<version>.jar` | The runtime: the shaded JAR from `mvn verify`, with all its dependencies. Its manifest carries `Implementation-Version: <version>`. |
| `persidom-mcp-server-<version>-embedded.jar`, `persidom-mcp-server-<version>.pom` | The runtime's own classes without its libraries, and the Maven POM that names those libraries, for applications that [embed](docs/embedding.md) it, such as the Spring Boot starter. Releases after `0.2.0-alpha.2` have them. |
| `persidom-mcp-skills-<version>.zip` | The contents of `skills/`, one folder per skill, in [Agent Skills](https://agentskills.io) format ([decision N](design/decisions.md#n-agent-neutral-by-default)), to unzip into an agent's skills folder. The build writes the release's version into each skill's `runtime-version` file, so the skill downloads the runtime JAR of the same release. |
| `persidom-mcp-server-<version>.cdx.json` | The runtime's software bill of materials (SBOM): every library in the JAR, in [CycloneDX](https://cyclonedx.org) JSON, written by the CycloneDX Maven plugin from the dependencies the build puts in the JAR. |
| `LICENSE.md`, `NOTICE.md` | The licenses and the notices for what the runtime bundles. `NOTICE.md` covers only what ships; sample notices stay in `samples/NOTICE.md`. |
| `SHA256SUMS` | SHA-256 of every file above, in `sha256sum` format. |

Every file also has a signed **build provenance** attestation ([below](#build-provenance)), which is stored on this
repository, not in the release.

Final releases and release candidates also go to **Maven Central**, as `io.github.djclarke:persidom-mcp-server`
([Maven Central](#maven-central)). Alphas and betas are on GitHub Releases only, and nothing goes to GitHub Packages.

The same files can be built locally, without GitHub, with `etc/release/build-release.sh <version>`; they land in
`target/release/`.

## Versions

- Releases use `MAJOR.MINOR.PATCH`, with an optional pre-release suffix `-alpha.N`, `-beta.N` or `-rc.N`: the first
  published is `0.1.0-alpha.2` (`0.1.0-alpha.1` was withdrawn for the rename and never published again). The tag is the version with a `v` in front (`v0.1.0-alpha.2`). The release workflow refuses
  any other form.
- A version with a suffix is marked **pre-release** on GitHub, so it never becomes the repository's "Latest" release.
- **`main` always keeps a `-SNAPSHOT` version** (now `0.2.0-SNAPSHOT`). The release build sets the version only in
  its own checkout (`versions:set`), so no release commit or version bump lands on `main`. The tag points at one
  commit on top of an ordinary `main` commit: it only sets the skill's `runtime-version` to the release, so an install from the tag
  uses the release's own runtime. The JAR built from that commit at the release version is the release.
- Move `main` to the next snapshot (`0.3.0-SNAPSHOT` after `0.2.0`) in an ordinary PR when the next release's scope changes the
  minor version. Pre-releases of the same version (`0.1.0-alpha.1`, `-alpha.2`, `-rc.1`, then `0.1.0`) don't need a
  bump.
- A version is released once. If something is wrong after publishing, release the next version; never move or
  reuse a tag.

## Draft first, publish later

Every release starts as a **draft**. A draft release on GitHub:

- is visible only to people with write access to the repository, so none of its files are public (its
  [attestation](#build-provenance) is: the files' names and checksums);
- **creates no tag** until it is published, so the [docs workflow](.github/workflows/docs.yml), which publishes a
  frozen docs version on every `v*` tag, does not run;
- can be deleted or rebuilt as often as needed. Its assets can be downloaded only with a signed-in account that has
  write access (`gh release download`), not with a plain URL.

This is how to rehearse the whole release, including the install journey from a definition repository such as
`chinook-mcp-sample`, without publishing anything.

### 1. Build the draft

1. Make sure `main` has what the release needs, including the user guide pages, and that its last docs run passed.
   Check that "What's new" in [`etc/release/release-notes.md`](etc/release/release-notes.md) covers the milestone's
   finished issues, and after a final release start it again for the next one.
   Check the Claude Code plugin's files with `claude plugin validate .`: CI doesn't, because that tool isn't open source.
   Pages that name a release write `{{ release }}`, which the docs build fills in: the tag's version in the docs
   frozen at a tag, and the last published release (the skill's `runtime-version` on `main`) in the draft docs.
2. Under **Actions → release → Run workflow**, pick `main` and enter the version (for example `0.1.0-alpha.3`). From
   the command line: `gh workflow run release.yml --ref main -f version=0.1.0-alpha.3`.
3. The [release workflow](.github/workflows/release.yml):
   1. runs the whole suite on the other supported Java versions (Eclipse Temurin 25), and stops if it fails there;
      everything after this runs on Eclipse Temurin 21;
   2. refuses the version if its tag already exists;
   3. commits the release's version in the skill's `runtime-version`, on top of the `main` commit, and pushes that commit to
      the branch `release/draft-v<version>` (deleted after publishing);
   4. runs `etc/release/build-release.sh`, which sets the version, runs `mvn clean verify` (all tests), and builds
      the files above into `target/release/`;
   5. writes the release notes from [`etc/release/release-notes.md`](etc/release/release-notes.md), naming the Java
      versions it was tested on ([Tested Java versions](docs/running-the-jvm.md#tested-java-versions));
   6. attests the build provenance of every file, and checks the attestation the way users do
      ([Build provenance](#build-provenance));
   7. deletes any earlier **draft** for the same tag (it refuses if a published release exists), and creates a new
      draft, targeting the exact commit it built, with the files attached. The run summary lists the checksums.

Running it again for the same version replaces the draft, including any notes edited by hand, so edit the notes
just before publishing, or edit the template.

### 2. Rehearse with the draft

Download the draft's files with your own `gh` sign-in and check them:

```sh
mkdir -p /tmp/emcp && cd /tmp/emcp
gh release download v0.1.0-alpha.3 --repo djclarke/Persidom-MCP --clobber
sha256sum -c SHA256SUMS                       # macOS: shasum -a 256 -c SHA256SUMS
java -jar persidom-mcp-server-0.1.0-alpha.3.jar --help
gh attestation verify persidom-mcp-server-0.1.0-alpha.3.jar --repo djclarke/Persidom-MCP \
    --signer-workflow djclarke/Persidom-MCP/.github/workflows/release.yml
```

To try it the way users will, use it from a definition repository. The private `chinook-mcp-sample` repository
installs the draft's JAR into the local Maven repository with its `etc/install-runtime.sh` and pins that version in
its `pom.xml`. The skills zip can be unzipped into a scratch project's `.agents/skills/` or `.claude/skills/`; its
skill downloads the runtime from the release, which a draft does not allow, so point it at the JAR you downloaded
with `export PERSIDOM_MCP_JAR=/tmp/emcp/persidom-mcp-server-<version>.jar`.

Anything that needs fixing is fixed on `main` by an ordinary PR; then run the workflow again for the same version.

### 3. Publish

When the rehearsal passes:

1. Under **Releases**, open the draft, check the target commit, the pre-release box and the notes, and choose
   **Publish release**.
2. Publishing creates the tag `v<version>` on the draft's target commit. The tag starts the docs workflow, which
   publishes the docs at that version and moves `latest` to it. A pre-release leaves `latest` on the last final
   release, once there is one ([decision F](design/decisions.md#f-pre-releases-dont-move-users-off-a-final-release)). Check **Actions → docs**; if it did not run, run
   **docs** by hand on the tag (**Run workflow**, "Use workflow from" the tag).
3. The release, its files and its tag are now public and permanent: don't delete or move them. Downloads need no
   sign-in: `https://github.com/djclarke/Persidom-MCP/releases/download/v<version>/<file>`.
4. Move the definitions that pin a release, such as `persidom-mcp.version` in `chinook-mcp-sample`'s `pom.xml`, to
   the new version. To fix a published release's docs, fix them on `main` and run **docs** on `main` with
   **release** set to the version: it republishes that version's docs from `main` (and keeps it `latest` unless you
   untick **latest**). Links in them still point at the release's tag.
5. Merge the PR that the [pin-release workflow](.github/workflows/pin-release.yml) opens when the release is
   published. It runs `etc/release/pin-release.sh <version>`, which pins the Claude Code plugin's marketplace entry
   to the tag `v<version>` with that version, and sets the skill's `runtime-version` to it, the runtime release the
   skill downloads ([decision K](design/decisions.md#k-skills-ship-without-a-clone)). If the workflow could not open
   the PR (Actions may not be allowed to create PRs), its summary links to the pushed branch; or run the script
   yourself and open the PR. It refuses a version with no tag: a draft's files can't be downloaded. Once a final
   release exists, publishing a pre-release opens no PR, so plugin and skill users stay on that final release (decision
   F); to pin a pre-release anyway, run **pin-release** by hand with its version. For a final release the workflow also
   moves the branch `latest-release` to the tag; nothing else is ever committed there.
   After merging, check a fresh plugin install in an empty home folder. The script must print the path of this
   release's JAR, with no warning:

   ```sh
   export HOME=$(mktemp -d)
   claude plugin marketplace add djclarke/Persidom-MCP && claude plugin install persidom-mcp@persidom
   sh "$(find "$HOME/.claude/plugins/cache" -name persidom-runtime.sh)"
   ```

6. For a final release or a release candidate, publish it on [Maven Central](#maven-central) too.
7. After a final release (no suffix), start the next docs draft as described in
   [CONTRIBUTING.md](CONTRIBUTING.md#the-published-site), and move `main` to the next snapshot if it isn't already
   (`pom.xml`, and the skill's `skill-version`, which a test keeps in step).

A draft that is no longer wanted can be deleted under **Releases**; it leaves nothing behind.

## Build provenance

The release workflow signs a statement of where the release's files were built: this repository, `release.yml`, the run
and `main`'s commit, with the SHA-256 of each file. It uses GitHub's
[artifact attestations](https://docs.github.com/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds)
(`actions/attest`), which sign with a short-lived Sigstore certificate for that run, so there is no key to keep. Users
check a file with `gh attestation verify`
([Check where a download was built](docs/getting-started.md#check-where-a-download-was-built)).

- **The attestation is public at once, also for a draft**, on this repository and in Sigstore's public log, which
  can't be edited. It shows the version and that a build was made; the files stay in the draft.
- Running the workflow again for the same version adds another attestation. The earlier ones stay valid for the files
  of the replaced draft, which nobody can download any more.
- It names `main`'s commit. The release's tag is one commit on top of it, with the skill's `runtime-version`.
- Files built on your own computer with `build-release.sh` have an SBOM, but no attestation.
- An image published later (such as a sample's database image or a public demo) must be attested the same way, by the
  workflow that builds it.

## Known vulnerabilities

Three things watch the libraries that ship in the JAR:

- **Dependabot** ([`.github/dependabot.yml`](.github/dependabot.yml)) opens a pull request for a library with a known
  fix, and a grouped update each week.
- **The [vulnerabilities workflow](.github/workflows/vulnerabilities.yml)** runs every Monday, and by hand. It checks
  `main`'s SBOM and the last final release's with [OSV-Scanner](https://google.github.io/osv-scanner/), and `main`'s
  libraries with [OWASP Dependency-Check](https://dependency-check.github.io/DependencyCheck/), which fails from CVSS 7.
  Two tools, because they read different databases (OSV and the NVD).
- **People**, through [SECURITY.md](SECURITY.md).

Run the workflow by hand before a release. When it fails, for each finding:

1. If a fixed version of the library exists, update to it. If the last final release is affected too, plan a release.
2. If the finding is wrong (Dependency-Check sometimes takes one library for another), or the vulnerable code can't be
   reached in Persidom MCP, a committer decides so and writes the reason in
   [`etc/security/`](etc/security): `osv-scanner.toml` or `dependency-check-suppressions.xml`. Name the one CVE, and
   never a whole library. If users' scanners can report it too, also say so in the [VEX file](#vex).
3. If it is real and has no fix yet, leave the workflow failing, and open a
   [security advisory](https://github.com/djclarke/Persidom-MCP/security/advisories) if users must act.

### VEX

[`.vex/persidom-mcp-server.openvex.json`](.vex/persidom-mcp-server.openvex.json) tells users' scanners which
vulnerabilities reported for our libraries don't affect the runtime, and why, in [OpenVEX](https://openvex.dev) format.
Each release's SBOM links to it on `main`, so a statement also reaches releases that are already out. For that reason:

- **Never move or rename the file**, and merge only statements a committer has checked. Users rely on them to ignore a
  finding.
- To add a statement, copy one, set its `timestamp` and the file's to now, and add 1 to the file's `version`. The
  product is `pkg:maven/io.github.djclarke/persidom-mcp-server`, with `@<version>` when it is true for that release
  only. The libraries go in `subcomponents`, without a version only if it is true for every version.
- `not_affected` needs a
  [justification](https://github.com/openvex/spec/blob/main/OPENVEX-SPEC.md#status-justifications), and an
  `impact_statement` that says why in plain words.
- If a statement stops being true, add a newer one with the new `status`. Don't delete the old one.

## Maven Central

Only final releases and release candidates go to Maven Central, because a version there can never be changed or
removed ([S30](design/decisions.md#s30-finals-and-release-candidates-go-to-maven-central)). Each has the runnable JAR,
the `embedded` JAR (the runtime's classes without its libraries, for [embedding](docs/embedding.md)), the sources, the
API documentation and the SBOM, all signed. The SBOM is `persidom-mcp-server-<version>-cyclonedx.json` there, with the
same content as the GitHub Release's `.cdx.json`. `0.2.0-rc.1` has it only on GitHub.

Publishing the GitHub Release starts the [central workflow](.github/workflows/central.yml). It:

1. stops for any version but `MAJOR.MINOR.PATCH` and `MAJOR.MINOR.PATCH-rc.N` (publishing an alpha or beta skips it);
2. builds the tag again and stops unless the runnable JAR is byte for byte the one in the release's `SHA256SUMS`;
3. runs `etc/release/central.sh <version>`, which signs the files and uploads them. Central checks them and holds them.

Then a committer opens [Deployments](https://central.sonatype.com/publishing/deployments), checks the files, and
chooses **Publish**, or **Drop** to discard them. It takes a while after that until Maven can download them. If the
workflow failed, fix the cause and run it by hand (**Run workflow**) with the version.

To see what would be uploaded, without an account, run the script with any GPG key (its passphrase in
`MAVEN_GPG_PASSPHRASE`) and look at `target/central-publishing/central-bundle.zip`:

```sh
etc/release/central.sh 0.2.0-rc.1 -DskipUpload=true
```

The Spring Boot starter has its own release workflow in
[its repository](https://github.com/djclarke/persidom-spring-boot). Publish the runtime on Maven Central first: the
starter depends on it. After the starter's release, move the version in
[the guide's Spring Boot page](docs/spring-boot.md#add-it-by-hand) to it.

### Setting it up, once

1. Sign in at [central.sonatype.com](https://central.sonatype.com) with the GitHub account `djclarke`, which gives the
   verified namespace `io.github.djclarke`. Check it under **Namespaces**.
2. Generate a [user token](https://central.sonatype.org/publish/generate-portal-token/) there.
3. Create a GPG key with a passphrase and publish its public half to a
   [key server Central reads](https://central.sonatype.org/publish/requirements/gpg/). Keep a backup of the key.
4. Add four [Actions secrets](https://docs.github.com/actions/security-guides/using-secrets-in-github-actions) to this
   repository, and the same four to the starter's:

| Secret | Value |
|---|---|
| `CENTRAL_USERNAME`, `CENTRAL_PASSWORD` | The two parts of the user token |
| `CENTRAL_GPG_PRIVATE_KEY` | The output of `gpg --armor --export-secret-keys <key id>` |
| `CENTRAL_GPG_PASSPHRASE` | The key's passphrase |

5. Run the [central-check workflow](.github/workflows/central-check.yml) in both repositories (**Actions →
   central-check → Run workflow**). It checks the secrets, the token and the key, and uploads nothing. It can't check that
   the account may publish to the namespace, which only an upload shows.

## Using a release from Maven

A final release or release candidate, from 0.2.0 on, comes from Maven Central by its coordinates. An alpha, a beta or
an older release is not in any Maven repository: put the downloaded files into the local one once, and then pin the
version as usual.

An application that [embeds](docs/embedding.md) the runtime, and the Spring Boot starter, need the `embedded` JAR and
the POM, with the version you downloaded:

```sh
mvn install:install-file -Dfile=persidom-mcp-server-<version>-embedded.jar \
    -DpomFile=persidom-mcp-server-<version>.pom -Dclassifier=embedded
```

`0.2.0-alpha.2` and earlier releases don't have those two files. Build one of them from its tag instead:

```sh
git clone --branch v0.2.0-alpha.2 https://github.com/djclarke/Persidom-MCP && cd Persidom-MCP
mvn org.codehaus.mojo:versions-maven-plugin:2.26.0:set -DnewVersion=0.2.0-alpha.2 -DgenerateBackupPoms=false
mvn install -DskipTests
```

A build that only runs the server needs the runnable JAR:

```sh
mvn install:install-file -Dfile=persidom-mcp-server-<version>.jar \
    -DgroupId=io.github.djclarke -DartifactId=persidom-mcp-server -Dversion=<version> -Dpackaging=jar
```
