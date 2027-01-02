---
name: zen-of-projects
description: Whether creating new projects or bringing existing ones into compliance, do these things.
---

# Automation & Agent Guidance

## One source of truth

Say each thing once and reference it elsewhere:

- **This Skill** owns general conventions, compatibility rules and the validation sequence.
- **The `zen-of-maintenance` Skill** owns the maintenance and incident routines and the `.factory/MAINTENANCE.md` bootstrap.
- **`AGENTS.md`** owns project facts only: what the project is, which Skills apply, exact build/test/dev commands, the MCP server name, gated or paid tests, and every **exception** to this Skill together with its reason (for example a required Java version, an allowed prerelease, or an intentional pin). Do not restate this Skill's general rules in `AGENTS.md`; write "Follow the `zen-of-projects` Skill" and record only what differs or is unique.
- **`.factory/MAINTENANCE.md`** is the bootstrap in `zen-of-maintenance`, verbatim. It contains no project-specific content.

When they disagree, this Skill wins for general conventions and `AGENTS.md` wins for its documented exceptions. Fix the drift in the same change rather than leaving two versions.

## Working in another project

When work moves into a project other than the one the session started in (another directory, or a repo attached with `add_repo`), that project's `AGENTS.md` and MCP servers apply to the work there:

- Read its `AGENTS.md`, and the Skills it names, before changing anything in it. Its facts and exceptions are the ones that count there, not the starting project's.
- Use the MCP servers in its `.mcp.json` and `.kiro/settings/mcp.json`. Most agents load MCP servers once, from the directory the session started in, so they may not have them. A server the session already has with the same URL is the same server (usually `skills` and `javadocs`); one that differs is not (`sbta` runs the starting project's build, and `blood-skill` serves the Blood release that project pins). If the agent can add a server to the running session, add it.
- When a server can't be loaded, use what `AGENTS.md` gives instead (for example `./sbta <task>` in that project's directory for the `sbta` server), and say in the result which servers were missing. For more than a small change, a new session started in that project's directory gets its servers.

## Maintenance Routine and Incident Routine

Both are in the `zen-of-maintenance` Skill, with the bootstrap. A routine that was sent here for one of them reads that Skill and follows the section of the same name: `skill://jamesward/skills/zen-of-maintenance/SKILL.md` from the `skills` MCP server (see "Skills and MCP live in the project"), or the files in `.factory/skills/zen-of-maintenance/` while an unmerged version is being tested. The Incident Routine is in its `incident-routine.md`.

## Project types

This file holds what applies to every project. What applies to one kind of project is in a file beside it: after this one, read each file whose row fits the project (a Scala server reads `scala.md` and `production-servers.md`). From the `skills` MCP server, read them as `skill://jamesward/skills/zen-of-projects/<file>`; with the Skill on disk, they are next to this `SKILL.md`; otherwise fetch `https://raw.githubusercontent.com/jamesward/skills/main/skills/zen-of-projects/<file>`. A section of `zen-of-projects` named elsewhere (for example "sbta" or "Blood Projects") is a heading in this file or in one of these.

| File | Read it for | Sections |
|---|---|---|
| `production-servers.md` | a server deployed to production (the Heroku apps), whatever its build | "Production Servers": "Scala (ZIO)", "Spring Boot", "Node.js", "Blood" |
| `scala.md` | an sbt project (`build.sbt`) | "Scala Projects": "Versions and Java", "Compatibility rules for upgrades", "Build structure and launchers", "Working on a dependency from source", "Resolvers", "sbta", "Compiler defaults", "Dependencies", "New Bootstrap", "Server Projects", "Library Projects", "sbt Plugin Projects", "Code Sample Projects", "Maven Central Badge", "Validation" |
| `maven-gradle.md` | a Maven (`pom.xml`) or Gradle (`build.gradle.kts`) project | "Maven and Gradle Projects": "Shared", "Maven", "Gradle" |
| `node.md` | a `package.json` with no JVM build | "Node.js Projects" |
| `buildpacks.md` | a Heroku buildpack | "Heroku Buildpack Projects" |
| `blood.md` | a `package.blood` or `workspace.blood` | "Blood Projects": "Updating Blood", "Updating Blood across projects" |
| `zen-of-websites` (a Skill) | a static website | "Website Projects" below |

# All Projects

These apply to every maintained project, whatever its type.

- **CI:** every maintained project has CI. It runs on push to the default branch and on pull requests, with one run per branch at a time:

  ```yaml
  on:
    push:
      branches: [main]   # the default branch
    pull_request:

  concurrency:
    group: ${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: true
  ```

  Every job sets `timeout-minutes`: 30, or more when its longest successful run needs it. Without it, a job stuck in a download's retries runs until GitHub's 6-hour limit.

- **Dependency cache in CI:** sbt and Maven jobs cache their dependencies with [better-cache-action](https://github.com/jamesward/better-cache-action), right after `actions/setup-java` (Blood jobs use it too, after `setup-blood`: "Blood Projects"):

  ```yaml
  - uses: actions/setup-java@v6
    with:
      distribution: temurin
      java-version: 25
  - uses: jamesward/better-cache-action@v1
  ```

  Don't use setup-java's `cache: sbt` or `cache: maven`, `actions/cache` for the same directories, or `coursier/cache-action`: remove them when adding it. setup-java's cache has no restore keys and leaves out sbt 2's `~/.cache/sbt/boot`, so every dependency update starts from an empty cache and downloads sbt and every dependency from Maven Central again. zio-acp's CI failed that way with `sbt cache is not found`, then `sbt server did not start within 300 seconds` while the launcher was still downloading sbt 2.1.3 (zio-acp#12). The action keeps the previous cache across an update, saves only on the default branch, and downloads from Google's Maven Central mirror first, with Maven Central as the fallback. Pass `working-directory` for a build outside the repository root, and `mirror: false` for a build that needs its own resolvers, recorded in `AGENTS.md` with its reason. A job that never runs on a push to the default branch, such as a release job that runs on tags, passes `key: <id of the CI job that saves the cache>` (for example `key: test`): the key defaults to the job's own id and only pushes to the default branch save, so without it that job never finds a cache. Gradle jobs use `gradle/actions/setup-gradle` instead, with the repositories in "Gradle".
- **Workflows written in Pkl:** when `.github/workflows/<name>.pkl` exists, `<name>.yaml` next to it is generated (it starts with `# Generated file. DO NOT EDIT.`). Never edit the YAML by hand, including to bump an action version: the versions come from the Pkl, usually from the [pklgha](https://github.com/jamesward/pklgha) package it amends or imports.
  - **Regenerate in the same PR** whenever the output can change: an edit to the `.pkl` file, a bump of a Pkl package it amends or imports, or a change to local modules it amends (pklgha's own workflows amend `../../src/*.pkl`, so changing a template default changes them). Use the command in the file's first-line comment or in `AGENTS.md`, run in `.github/workflows/`: usually `pkl eval -f yaml -o <name>.yaml <name>.pkl`, or `pkl eval --multiple-file-output-path . <name>.pkl` for a module that writes several files. Then check that `git diff` on the YAML shows only the change you meant. A PR that changes the Pkl but not its YAML isn't validated: CI runs the old workflow.
  - **Pkl package versions are dependencies.** Bump the version in `package://pkg.pkl-lang.org/github.com/jamesward/pklgha/pklgha@<version>#/...` URIs to the latest release (tags `pklgha@X.Y.Z`; find it with `git ls-remote --tags https://github.com/jamesward/pklgha`), the same in every workflow of the repo, then regenerate. If the regenerated YAML would move an action to an older version, the committed YAML was edited by hand (for example by a Dependabot PR before the factory removed Dependabot), and the versions it has aren't in any pklgha release yet. Don't override the versions in the workflow's `.pkl` and don't hand-edit the YAML: action versions belong in pklgha, whose own routine bumps them in `src/*.pkl` and releases them. For this run, keep the current pklgha version and the YAML as they are, and say so in the PR; that isn't a reason to hold it. A later run adopts the pklgha release that emits versions at least as new.
  - **The `pkl` CLI:** the factory's cloud environment puts `pkl` on the `PATH`. If it's missing, use the Java build from the Google Maven Central mirror: `curl -fsSL -o /tmp/pkl.jar https://maven-central.storage-download.googleapis.com/maven2/org/pkl-lang/pkl-cli/<version>/pkl-cli-<version>-all.jar` and run `java -jar /tmp/pkl.jar eval ...` (`<version>` is the latest `org.pkl-lang:pkl-cli`). In cloud sessions TLS goes through a proxy, so fetching `package://` URIs needs its CA: the environment's `pkl` sets that up. If a `package://` fetch still fails with a certificate error, pass `--ca-certificates /root/.ccr/ca-bundle.crt` to `pkl eval`. If you can't run Pkl, the change can't be validated: in the rolling PR follow the stop rule, and for an issue fix comment on the issue instead of opening the PR. Don't open a PR with stale YAML and a note asking someone to regenerate it.

- **`AGENTS.md`:** every project has one. It holds the project facts listed in "One source of truth", in this order, and nothing that restates a Skill:
  1. What the project is, in a sentence or two.
  2. **Skills.** "Follow the `zen-of-projects` Skill" plus the other Skills that apply and what each is for. For Scala projects that's always both of these, by name:
     - "For Scala 3 and ZIO code (writing or reviewing it), follow `zen-of-scala`."
     - "For design, domain modeling, effects and testing strategy, follow `zen-of-james`."

     Also say that they come from the `skills` MCP server (see "Skills and MCP live in the project"), and to read the relevant ones before working.
  3. **MCP:** the servers (`skills`, plus `sbta`, `javadocs` or `blood-skill` where the project has one), how each agent reaches them, and that tools may be deferred (load them with ToolSearch).
  4. **Build, test and dev commands:** the exact full validation command, how to run the app in dev, and which tests are gated, paid or need Docker.
  5. **Maintenance routine:** `.factory/MAINTENANCE.md`, and that a scheduled routine runs it. The schedule is set outside the repo, so don't record a frequency. For a production server, also that heroku-ops fires it for incidents.
  6. **Exceptions** to the Skills, each with its reason.
- **License:** every public repo has a license file in its root, Apache 2.0 by default (`LICENSE`, the unmodified text from https://www.apache.org/licenses/LICENSE-2.0.txt).
  - **When it's missing:** if the build metadata or the README already declares the project's license, add that license's text, with the copyright holder and year where it has them. Otherwise add Apache 2.0. The daily factory sync does the Apache 2.0 case, so a routine usually only has to add a declared one. In a fork, leave it to the upstream project.
  - **Never change an existing license**, or replace a declared one with Apache 2.0: that's the owner's decision. When the license file, the build metadata and the README name different licenses, open a `needs-human` issue that quotes them.
- **Dependency updates:** the project's `.factory/MAINTENANCE.md` routine keeps dependencies current. Don't add Dependabot version or security update PRs, or Renovate. The factory keeps Dependabot alerts on.
- **Skills and MCP live in the project:** declare every MCP server at the project level, in `.mcp.json` (approved in `.claude/settings.json`'s `enabledMcpjsonServers`) and `.kiro/settings/mcp.json`, so every agent and every machine gets the same tools. James Ward's Skills come from one of them, `skills`, which serves the `main` branch of [jamesward/skills](https://github.com/jamesward/skills):

  ```json
  { "mcpServers": { "skills": { "type": "http", "url": "https://mcp.jamesward.com/" } } }
  ```

  - The server checks `main` every minute, so a merged Skill change reaches every project without a release or a change in the project.
  - Skills from anywhere else come from a separate server entry for [SkillsJars](https://www.skillsjars.com), `https://www.skillsjars.com/mcp`, with one `skill` parameter per SkillsJar. `groupId:artifactId` is the latest release. Pin a version (`groupId:artifactId:version`) only where a Skill must match another pin. Every `skill` must name a published SkillsJar version. One that doesn't makes every request to the server fail with HTTP 400, and the project's agents get no Skills from it.
  - Kiro and interactive Claude Code sessions list them as Skills (Claude Code names them `skills:<name>`). `claude -p`, Claude Code's cloud scheduled tasks and `--cloud` sessions don't load MCP skills, so there read them as resources: `ListMcpResourcesTool` and `ReadMcpResourceTool` (deferred; load them with ToolSearch), for example `skill://jamesward/skills/zen-of-projects/SKILL.md`.
  - The factory sync owns the `skills` and `blood-skill` entries in managed repos.
  - Don't add a SkillsJars build plugin, a `com.jamesward:skills` dependency or an extracted `.kiro/skills/` for these Skills. When aligning a project, remove them, the extraction commands in `AGENTS.md` and CI, and the `.kiro/skills/` line in `.gitignore`. Keep SkillsJars where it's what the project builds or demonstrates (the SkillsJars plugins, their tests and examples).
  - Vet third-party Skills before adding them. Automated scanning is not a substitute for reviewing instructions that an agent will execute.
- **Service dependencies:** use Testcontainers for databases, queues and similar services in local development and tests, pinned to the production version.
- **Container images track production.** A Testcontainers image stands in for a production service, such as a Heroku Postgres or Heroku Key-Value Store (Valkey) add-on. Pin it to the major.minor version that production runs, not to the newest image. Don't bump it during the maintenance routine. Only change it when `AGENTS.md` records that production moved to a new version. `AGENTS.md` lists each image with the production service and version it mirrors. Floating tags like `8.1` count as pins; don't replace them with exact patch tags.
- **Docker for tests:** a project needs Docker when its build depends on Testcontainers (for example `org.testcontainers` or `testcontainers-scala` in `build.sbt`, `project/*.scala`, `pom.xml` or `build.gradle.kts`, or `blood-testcontainers` in `package.blood` or `workspace.blood`) or `AGENTS.md` says its tests do. Tests that return early without a daemon still count as passed, so a green run without Docker hasn't run them. Projects that don't need Docker skip this. Before running the tests of one that does, make sure the daemon is up:

  ```bash
  docker info >/dev/null 2>&1 || { mkdir -p /var/log/docker; nohup dockerd > /var/log/docker/dockerd.log 2>&1 & disown; for i in $(seq 1 30); do docker info >/dev/null 2>&1 && break; sleep 2; done; docker info >/dev/null 2>&1 || tail -20 /var/log/docker/dockerd.log; }
  ```

  In Claude Code cloud sessions Docker is installed but not running, and its init script fails (`ulimit: error setting limit (Operation not permitted)`), so start `dockerd` directly as above. Pulling images needs the environment's network access set to **Full**; a TLS or network error on `docker pull` usually means it isn't. Docker Hub also rate-limits shared cloud IPs (`429 Too Many Requests` on a base-image `HEAD`): retry the `docker build`/`pull` a few times with a pause before treating it as a failure. A `docker build` or container that fetches over HTTPS itself (`apk add`, `apt-get`, `curl` in a `Dockerfile`) fails in cloud sessions with `certificate verify failed`, although `docker pull` works: the daemon's pulls go through the proxy settings, but a container's own HTTPS goes through the session's TLS-intercepting proxy, whose CA the image doesn't trust (blood-fetch#8: `apk add` in `tools/tls12` failed with `error:0A000086:SSL routines:tls_post_process_server_certificate:certificate verify failed`). That isn't the change under test: when the test fails the same way with the run's changes reverted and passed in the default branch's latest CI run, handle it like a live-service test in zen-of-maintenance step 6 (quote the error in the PR, treat the PR's CI as the authority, and don't skip or change the test). Don't change the project's `Dockerfile` to trust the proxy's CA. The Docker-backed tests fail with "Unable to find image" until the image exists. If Docker still can't start, say so and quote the log; don't skip or disable the Docker-backed tests, and don't merge on local results alone: let CI run them.

- **Tests against live services:** a test that reads live data (Maven Central's latest version of an artifact, for example) compares against the same lookup made in the test, or checks the shape of the answer, not a pinned value. A pinned value breaks the default branch on the next upstream release (javadoccentral's `AppSpec` expected jquery `4.0.0` and failed when 4.1.0 came out).

- **Published libraries deprecate before removing.** When a release replaces a public API, keep the old one in that release, marked deprecated with what to use instead and what behaves differently (Scala: `@deprecated("use <replacement>; <difference>", "<version>")`; Java: `@Deprecated(since = "<version>")` with a `@deprecated` Javadoc tag that says the same). Remove it in a later release, and say in its release notes how to migrate. Consumers' maintenance routines then see the deprecation under `-Werror` while both APIs exist and can migrate as part of a bump (zio-http-guard 0.3.0 removed `BadActorMiddleware` without a deprecation, and consumers had to read both versions' sources to find `Probe.suspectPath`).

- **Python tools and scripts:** code that a routine runs with `python3` (a site's generation tools, hooks, helper scripts) targets Python 3.11, the `python3` on the `PATH` in the factory's cloud environment (`/usr/local/bin/python3`, 3.11.18). Don't use syntax or library features from later versions: a backslash inside an f-string's `{...}` (3.12) once failed happypathprogramming's `make_llms.py` with `SyntaxError: f-string expression part cannot include a backslash` (MindviewLLC/podcast#13). The image also has `python3.13`, but don't switch to it to get past such an error; fix the code. Record 3.11 as the minimum in the project's docs, and have CI use `actions/setup-python` with `python-version: "3.11"` and compile every script (`python -m compileall -q <dirs>`), so code that needs a newer Python fails in CI even when CI doesn't run that script.

- **Browser tests:** tests that drive a headless Chrome (for example with kyo-browser) use a system Chrome or Chromium when one is available, through an environment variable (json-paste reads `KYO_BROWSER_CHROME`) or the first of `google-chrome`, `chromium`, `chromium-browser` on the `PATH`, and download one only as a fallback. The factory's cloud environment links its preinstalled Playwright Chromium as `chromium` on the `PATH`, because kyo-browser's download of `chrome-headless-shell` fails to extract there (`BrowserSetupFailedException: failed to extract ... chrome-headless-shell-linux64.zip ...: Failure(1)`). If a browser test still fails while setting up the browser, check `command -v chromium` and `ls /opt/pw-browsers`, quote the result in the report, and stop as step 6 says.

# Website Projects

Static websites follow `zen-of-websites` for what is specific to sites: the spec and generated files, contribution triage, publishing, SEO, agent readiness and Lighthouse. Everything in this Skill about the rolling PR, merging, escalation and steps 8 and 9 still applies. Their `AGENTS.md` names both Skills.
