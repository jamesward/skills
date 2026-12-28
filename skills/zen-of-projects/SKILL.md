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

Both are in the `zen-of-maintenance` Skill, with the bootstrap. A routine that was sent here for one of them reads that Skill and follows the section of the same name: `skill://jamesward/skills/zen-of-maintenance/SKILL.md` from the `skills` MCP server (see "Skills and MCP live in the project"), or `.factory/skills/zen-of-maintenance/SKILL.md` while an unmerged version is being tested.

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

- **Dependency cache in CI:** sbt and Maven jobs cache their dependencies with [better-cache-action](https://github.com/jamesward/better-cache-action), right after `actions/setup-java`:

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
- **Service dependencies:** use Testcontainers for databases, queues and similar services in local development and tests, pinned to the production version (see "Container images track production").
- **Docker for tests:** a project needs Docker when its build depends on Testcontainers (for example `org.testcontainers` or `testcontainers-scala` in `build.sbt`, `project/*.scala`, `pom.xml` or `build.gradle.kts`, or `blood-testcontainers` in `package.blood` or `workspace.blood`) or `AGENTS.md` says its tests do. Tests that return early without a daemon still count as passed, so a green run without Docker hasn't run them. Projects that don't need Docker skip this. Before running the tests of one that does, make sure the daemon is up:

  ```bash
  docker info >/dev/null 2>&1 || { mkdir -p /var/log/docker; nohup dockerd > /var/log/docker/dockerd.log 2>&1 & disown; for i in $(seq 1 30); do docker info >/dev/null 2>&1 && break; sleep 2; done; docker info >/dev/null 2>&1 || tail -20 /var/log/docker/dockerd.log; }
  ```

  In Claude Code cloud sessions Docker is installed but not running, and its init script fails (`ulimit: error setting limit (Operation not permitted)`), so start `dockerd` directly as above. Pulling images needs the environment's network access set to **Full**; a TLS or network error on `docker pull` usually means it isn't. Docker Hub also rate-limits shared cloud IPs (`429 Too Many Requests` on a base-image `HEAD`): retry the `docker build`/`pull` a few times with a pause before treating it as a failure. The Docker-backed tests fail with "Unable to find image" until the image exists. If Docker still can't start, say so and quote the log; don't skip or disable the Docker-backed tests, and don't merge on local results alone: let CI run them.

- **Tests against live services:** a test that reads live data (Maven Central's latest version of an artifact, for example) compares against the same lookup made in the test, or checks the shape of the answer, not a pinned value. A pinned value breaks the default branch on the next upstream release (javadoccentral's `AppSpec` expected jquery `4.0.0` and failed when 4.1.0 came out).

- **Published libraries deprecate before removing.** When a release replaces a public API, keep the old one in that release, marked deprecated with what to use instead and what behaves differently (Scala: `@deprecated("use <replacement>; <difference>", "<version>")`; Java: `@Deprecated(since = "<version>")` with a `@deprecated` Javadoc tag that says the same). Remove it in a later release, and say in its release notes how to migrate. Consumers' maintenance routines then see the deprecation under `-Werror` while both APIs exist and can migrate as part of a bump (zio-http-guard 0.3.0 removed `BadActorMiddleware` without a deprecation, and consumers had to read both versions' sources to find `Probe.suspectPath`).

- **Python tools and scripts:** code that a routine runs with `python3` (a site's generation tools, hooks, helper scripts) targets Python 3.11, the `python3` on the `PATH` in the factory's cloud environment (`/usr/local/bin/python3`, 3.11.18). Don't use syntax or library features from later versions: a backslash inside an f-string's `{...}` (3.12) once failed happypathprogramming's `make_llms.py` with `SyntaxError: f-string expression part cannot include a backslash` (MindviewLLC/podcast#13). The image also has `python3.13`, but don't switch to it to get past such an error; fix the code. Record 3.11 as the minimum in the project's docs, and have CI use `actions/setup-python` with `python-version: "3.11"` and compile every script (`python -m compileall -q <dirs>`), so code that needs a newer Python fails in CI even when CI doesn't run that script.

- **Browser tests:** tests that drive a headless Chrome (for example with kyo-browser) use a system Chrome or Chromium when one is available, through an environment variable (json-paste reads `KYO_BROWSER_CHROME`) or the first of `google-chrome`, `chromium`, `chromium-browser` on the `PATH`, and download one only as a fallback. The factory's cloud environment links its preinstalled Playwright Chromium as `chromium` on the `PATH`, because kyo-browser's download of `chrome-headless-shell` fails to extract there (`BrowserSetupFailedException: failed to extract ... chrome-headless-shell-linux64.zip ...: Failure(1)`). If a browser test still fails while setting up the browser, check `command -v chromium` and `ls /opt/pw-browsers`, quote the result in the report, and stop as step 6 says.

# Production Servers

These apply to every project whose merge to the default branch deploys a Heroku app: Scala servers ("Heroku deploys" under "Server Projects"), Spring Boot and other Maven or Gradle servers, and Node.js servers. heroku-ops and the owner read these apps' logs to find and diagnose incidents, so the logs have to be parseable and joinable. The reasons are in `DESIGN.md` (13) of `jamesward/projects`.

- **One JSON object per line on stdout.** Heroku's log router splits on newlines, so a multi-line stack trace becomes unrelated events. Log JSON with `timestamp`, `level` and `message` fields; put a stack trace in a `cause` (or `stack_trace`) field of the same line, where its newlines are escaped; and give every annotation or MDC entry its own top-level field. Logs from libraries (SLF4J, Netty, drivers) go through the same logger and format. Production logs at INFO and above; DEBUG is for local development. Never log credentials, tokens or request bodies.
- **A brief outage of a dependency logs at WARN.** A loop that retries logs a dependency it can't reach (a refused or timed-out connection) at `WARN` until the failures have lasted a minute, then at `ERROR`: heroku-ops alerts on 10 `ERROR` lines in 5 minutes, and a blip that heals by itself isn't an incident (rpms#4: a database unreachable for 30 seconds, retried every 2 seconds at `ERROR`, started an incident run). Other failures log at `ERROR` at once.
- **A request id on every entry made while a request is handled.** Heroku's router puts a unique id in the `X-Request-ID` header of every request (it keeps a client-supplied one of 20 to 200 ASCII letters, digits or `+/=-`) and prints the same value as `request_id` in its own log line. Log it as the top-level field `request_id` on every entry written during the request, including the request-served line, so a router line, the app's lines and an error join on it. Entries outside a request (startup, background jobs) have no `request_id`, and a request without the header (local development, tests) gets none either; don't invent one. Cover it with a test that sends the header and checks that an entry made by the handler carries it.
- **Runtime metrics on.** Every production app has the Heroku Labs feature `log-runtime-metrics` (free): `heroku labs:enable log-runtime-metrics -a <app>`, then a restart. Heroku then writes, for each dyno about every 20 seconds, `sample#memory_total`, `memory_rss`, `memory_cache`, `memory_swap`, `memory_quota` and `load_avg_1m/5m/15m` into the log stream, so memory pressure shows in the logs before it becomes R14 errors, on every dyno type (Heroku's metrics API covers only Standard and Performance dynos). Heroku writes these lines, so they aren't JSON; heroku-ops parses them as they are. It isn't available for Fir-generation apps. Turning it on changes the app's Heroku settings, so the maintenance routine doesn't: if `AGENTS.md` doesn't say it is on, say in the report that the owner should enable it (and `needs-human` an open PR or issue for it). The factory's `heroku control` routine reports watched apps without it.
- **An abuse guard in front of every public route.** Anyone on the internet reaches these apps, and the owner pays for what they do. Every request passes a guard that identifies the client (the `X-Forwarded-For` hop Heroku's router appends), answers scanner probes (`/.env`, `*.php`, `/wp-admin`) with a cheap `404` and flags the client, and gives each client a budget for the routes that do costly work: a download or parse of third-party content, a clone, storage, a paid API call, a publish. A budget is of requests per client, not distinct keys, unless the cost is per key (a cache miss). Thresholds, actions and an `observe` mode are config vars, so a new flood is handled with config rather than a deploy. A bound inside the app on work that runs past its request (a semaphore on concurrent jobs) stays in the app: the guard bounds requests, not what they start. Test that a client past its budget gets `429` while its other requests and other clients pass, and that a probe is a `404` that flags the client.
- **Record it.** `AGENTS.md` says that the app logs JSON with `request_id`, which logger does it, that runtime metrics are on, and which routes the guard budgets (with their config vars).
- **Adding this to an existing app** changes what the app logs and how, and which requests it refuses, so it is alignment beyond version bumps (`zen-of-maintenance` Maintenance Routine step 7): its own PR, labeled `needs-human`, never merged by the routine.

### Scala (ZIO)

Use `zio-logging` with its console JSON logger and the SLF4J bridge, so Java libraries log through ZIO. The reference is `AppLogging.json` in `jamesward/javadoccentral` (`zio-logging` and `zio-logging-slf4j2-bridge`; `consoleJsonLogger` with a format of `timestamp`, `level`, `thread`, `message`, `cause` and `LogFormat.annotations`; the default loggers removed; an INFO floor). Install it as the app's `bootstrap` layer, not with `.provide`, so fibers the server forks inherit it. The request id is a log annotation. With zio-http, apply the annotation outside `requestLogging`, so the request-served line carries it too:

```scala
val requestId = Middleware.logAnnotate((req: Request) =>
  req.headers.get("X-Request-ID").map(LogAnnotation("request_id", _)).toSet)

routes @@ Middleware.requestLogging() @@ requestId
```

Code that forks work outside the request (a daemon fiber, a scheduled job) doesn't inherit the annotation, which is the intended behavior. Test it with `ZTestLogger.logOutput`: run the routes with and without the header and compare each entry's `annotations.get("request_id")`.

With zio-http, the guard is `com.jamesward:zio-http-guard` (`com.jamesward.zio_http_guard.guard.Guard`), applied outermost to all of the app's routes, MCP included, with the request logger inside it so its lines carry the guard's `client_ip`, `guard_tier` and `guard_reason`. Its README lists the detectors and the `GUARD_*` config vars; the references are `JavadocsGuard` in `jamesward/javadoccentral` and `SkillsJarsGuard` in `skillsjars/skillsjars`. Use at least:

- `Probe.path` with `Probe.suspectPath`, judging the path without its `.well-known` segments: MCP clients' OAuth discovery also asks under the endpoint (`/mcp/.well-known/oauth-protected-resource`), which `suspectPath` allows only as the first segment, and a probe flags the whole client (it locked Codex out of javadocs.dev's `/mcp`).
- `NewKeyPerClient` for each costly route, with its own config prefix (`NewKeyPerClient.settings("GUARD_DEPLOY", defaults)`) and defaults sized for the route. An MCP `tools/call` that does the same work counts against the same budget (`JavadocsGuard.mcpAsApi`).
- `ClientHints.detector`.

```scala
routes @@ Middleware.requestLogging(loggedRequestHeaders = ClientId.identifyingHeaders) @@ requestId @@ Guard.fromEnvironment
```

Build the guard in a layer (`ZLayer.scoped(Guard.make(...))`, its config from `ZIO.config(GuardConfig.config())`) provided with the app's other layers. In tests, apply a built guard's `middleware` to stub routes and send `X-Forwarded-For`: a request without it isn't judged.

### Spring Boot

Use Spring Boot's built-in structured logging: `logging.structured.format.console=logstash` (or `ecs`) in `application.properties`, which puts MDC entries in the JSON as fields and a stack trace in a single field. Put the header in the MDC with a servlet filter that sets `request_id` first and removes it in `finally`; keep that filter first in the chain so every later entry has it.

### Node.js

Use `pino`, which writes one JSON object per line, with `pino-http` for requests. Make its `genReqId` return the `X-Request-ID` header, and bind the value as `request_id` on the per-request logger (`req.log`) that handlers log through.

# Scala Projects

## Versions and Java

- Use the latest **stable, non-prerelease** sbt 2.x release. Do not select versions containing qualifiers such as `RC`, `M`, or `SNAPSHOT` merely because Maven metadata sorts them as latest. Resolve versions through [javadocs.dev](https://www.javadocs.dev/org.scala-sbt/sbt), then confirm ambiguous results against the [official sbt download page](https://www.scala-sbt.org/download/).
- Use the latest stable Scala release from `org.scala-lang:scala-library`, except where the compatibility rules below say otherwise: published libraries use the Scala LTS and sbt plugins use sbt's Scala. Reject prerelease versions and confirm ambiguity against the [official Scala download page](https://www.scala-lang.org/download/).
- Resolve the latest stable version of every plugin and dependency, then pin the exact version in the build. Never leave `<latest version>` or an open version range in a finished project.
- Use Java 25 LTS for local development and CI (`java-version: 25` with `actions/setup-java`), unless `AGENTS.md` documents a reason for another version. A library can still target older bytecode (for example `-release 17`); record the target in `AGENTS.md`.

## Compatibility rules for upgrades

"Latest stable" is constrained by these rules. Automated version bumps often break them.

- **sbt plugins use sbt's Scala.** An sbt 2 plugin's Scala 3 `scalaVersion` must equal the `scala3-library_3` version in the `org.scala-sbt:sbt` POM of the oldest sbt 2 the plugin supports: the sbt 2 entry of `pluginCrossBuild / sbtVersion` (the floor, `2.0.0` by default), or `project/build.properties` when the plugin doesn't set one. sbt 2.0.0 through 2.0.9 use 3.8.4; sbt 2.1.x uses 3.9.0. Never bump a plugin's Scala on its own, and don't bump a cross-built plugin's Scala when only `project/build.properties` moves: an older sbt's build compiler can't read newer TASTy (`Could not read definition method taskKey in .../main-settings_3-2.0.0.jar`). Plugins cross-built for sbt 1 use the latest Scala 2.12.x with `-deprecation -Xfatal-warnings`, because 2.12 has no strict equality. Scripted test fixtures follow the same rule.
- **Published libraries use the Scala LTS.** A library published to Maven Central pins `scalaVersion` to the newest patch of the latest Scala LTS line (3.9.x, as of 3.10.0), not to Scala Next. Bump the patch, and move to a new LTS line once it's released, but never move a library to Scala Next. `get_latest_version` returns Scala Next, so find the patch with `latest_stable org.scala-lang:scala3-library_3 3.9.` (see "How to find versions"). The reasons and the checks are in `zen-of-scala` "Scala Version". Applications, servers and samples use the latest Scala Next.
- **Java 25 bytecode needs Java 25.** Some libraries publish class file version 69, for example Kyo `1.0.0-RC*` and `html-to-markdown` 3.x. Older JDKs fail on them with `UnsupportedClassVersionError`, which is one more reason to stay on the Java 25 default. After a failed build on the wrong JDK, run `clean` before validating again.
- **JDK 24+-only JVM flags.** Flags such as `--sun-misc-unsafe-memory-access=allow` are fine on the Java 25 default. In a project that must also build or run on an older JDK (documented in `AGENTS.md`), they stop that JDK from starting: use `-Dsun.misc.unsafe.memory.access=allow` instead, which older JDKs ignore (it works in native-packager's `application.ini` too), or add the flag conditionally inside `Def.uncached { ... }`, because sbt 2 caches JDK-dependent task results across JDK switches.
- **Prereleases only when there is no stable release.** An example is Kyo 1.0.0-RC*. Take the newest such release only if the tests pass, and record the exception in `AGENTS.md`.
- **Intentional pins.** Keep a version that `AGENTS.md` documents as intentionally pinned, such as one used by a bug reproducer.
- **Container images track production.** A Testcontainers image stands in for a production service, such as a Heroku Postgres or Heroku Key-Value Store (Valkey) add-on. Pin it to the major.minor version that production runs, not to the newest image. Don't bump it during the maintenance routine. Only change it when `AGENTS.md` records that production moved to a new version. `AGENTS.md` lists each image with the production service and version it mirrors. Floating tags like `8.1` count as pins; don't replace them with exact patch tags.
- **Deprecations break the build under `-Werror`.** Migrate to the replacement API rather than suppressing the warning. For example, replace `ZIO.done(exit)` with `exit`, and replace a library's deprecated alias with its new name.
- **Archived or renamed artifacts.** When a dependency is archived or superseded (for example `zio-bedrock-converse` replaced by `zio-bedrock`), migrate to the successor. Do not keep bumping the old artifact.
- **A new major version can raise the required JDK.** Before taking a major bump, check its minimum Java version: release notes, the published POM's `<prerequisites>`, or the class file version. JUnit 6 and Spring Boot 4 require Java 17, for example. If that is above the project's documented Java baseline (see `AGENTS.md`), stay on the newest release of the current major line (`latest_stable <group:artifact> <major>.`) and record why in `AGENTS.md`. This applies to test frameworks and build plugins too, because they run on the build JDK.
- If a bump breaks the build and cannot reasonably be fixed, follow the escalation step in the `zen-of-maintenance` Maintenance Routine.

## Build structure and launchers

- Write settings in flat `build.sbt` style, for example top-level `scalaVersion := "<version>"` rather than wrapping ordinary settings in `projectRef.settings(...)`. Multi-project builds may still use project declarations for topology, aggregation, dependencies, and plugin enablement.
- The project's launchers are `sbta` and `sbta.bat` (see "sbta"), in the project root, with the POSIX executable bit committed on `sbta`. Don't keep `sbt` or `sbt.bat` next to them.

## Working on a dependency from source

To change a library and the project that uses it together, build the project against the library's local checkout instead of its released artifact with [sbt-local-deps](https://github.com/jamesward/sbt-local-deps). The build keeps its ordinary `libraryDependencies`; nothing in it switches.

- Add the latest stable plugin to `project/plugins.sbt`, and `/.local-deps` to `.gitignore`:

  ```scala
  addSbtPlugin("com.jamesward" % "sbt-local-deps" % "<latest stable version>")
  ```

- List the checkouts in `.local-deps`, in the build's root: one directory a line, relative to the root or absolute. A line starting with `#` is off, so a library can be switched back to its release without removing it:

  ```text
  ../zio-evals
  #../zio-http-mcp
  ```

  A library dependency with the same organization and name as one of a listed build's projects then comes from that project, in the same configurations (`% Test` stays test-only), with the checkout's own dependencies. A listed library that depends on another listed one gets that one's source too. `localDeps` shows what the file replaces.
- The file is a build source: editing it reloads the build at the next command, through the sbta tools and `./sbta` alike, with no restart and no system property. The file is each developer's own and is never committed; a build without it uses the releases.
- In `AGENTS.md`, list the libraries that can come from source and their expected checkout paths. Don't use `publishLocal` for this (see "Resolvers") unless the library can't be loaded as a build.
- sbt then loads the library's build into this build's sbt, and the tools run tasks in both (for example `sbt-task` with `<library project>/test`). Project names must differ across the builds: sbt 2 puts every loaded build's output under this build's `target/out` by project name, so two unnamed `root` projects fail with "Overlapping output directories". To work in the library as its own build (its tests, `publish-local`), pass the tools `build: "../<library>"`: the same `sbta` server drives that build's sbt, so no second MCP server is needed.
- Replace a `-Dlocal` flag (`sys.props.contains("local")` with `RootProject`/`dependsOn` and `libraryDependencies` behind it) with the plugin: a newly started sbt server silently drops the flag and builds against the releases.

## Resolvers

- Use sbt's default resolvers: Maven Central plus the `local` Ivy repository. Never commit resolver configuration to a project. That rules out a `project/repositories` file, `-Dsbt.repository.config` or `-Dsbt.override.build.repos` in `.sbtopts` or `.jvmopts`, mirror URLs, and `Resolver.mavenLocal`, `Resolver.file`, or `file://` resolvers in the build.
- To test against an unpublished artifact, use `publishLocal`. The `local` Ivy repository is already a default resolver, so no resolver change is needed. If a test really needs another resolver, keep it ephemeral: pass it for that one invocation (for example `./sbta 'set resolvers += Resolver.mavenLocal' test`) and make sure it is not in the committed diff.
- Mirrors are environment configuration for sbt and Maven: no mirror URLs or extra repositories committed for it. An environment can prefer a mirror with a user-level Maven `~/.m2/settings.xml` profile (activated by default) whose repository and plugin repository is the mirror, with Maven Central as the fallback. Gradle is the exception: its builds commit the repository order (see "Gradle").
- An automated environment that gets rate-limited by Maven Central can put a mirror first in the user-level `~/.sbt/repositories`, with Maven Central as the fallback, and add `-Dsbt.override.build.repos=true` to the user-level `~/.config/sbt/sbtopts`:

  ```text
  [repositories]
    local
    google-maven-central: https://maven-central.storage-download.googleapis.com/maven2/
    maven-central
  ```

  The sbt launcher and the build then download from the Google mirror and fall back to Maven Central for anything the mirror lacks, such as a release from the last few hours. With `sbt.override.build.repos=true`, sbt ignores `resolvers` declared in the build. Add any extra repository a project needs to the environment's list instead.

  `sbtopts` only reaches sbt started through the `./sbta` (or `./sbt`) script. A nested sbt, such as the one `scripted` launches for sbt plugin tests, runs `java -jar sbt-launch.jar` with a temporary `sbt.global.base` and ignores both files. Give every JVM the settings with the environment variable `JDK_JAVA_OPTIONS=-Dsbt.repository.config=$HOME/.sbt/repositories -Dsbt.override.build.repos=true` (expanded to the real path).

## sbta

[sbta](https://github.com/jamesward/sbta) is the project's sbt launcher and its MCP server. `./sbta <args>` is sbt: the same options, `.sbtopts`/`.jvmopts`, and sbtn for sbt 2. `./sbta --mcp` is an MCP stdio server for the build, a client of sbt's own server: it starts sbt when it isn't running, and sbt keeps running after it, shared with your own `./sbta` commands. There's no sbt plugin, port or build setting.

- **Launchers:** commit `sbta` and `sbta.bat` from the latest release in the project root, with the executable bit on `sbta`, and remove `sbt` and `sbt.bat`:

  ```bash
  curl -fsSL -o sbta https://github.com/jamesward/sbta/releases/latest/download/sbta
  curl -fsSL -o sbta.bat https://github.com/jamesward/sbta/releases/latest/download/sbta.bat
  chmod +x sbta
  ```

  The scripts pin their sbta version (they download its jar from the GitHub release on first use), so keep them at the latest release. CI, docs and scripts use `./sbta`; the Heroku buildpacks run `./sbta` when it's there.
- **MCP config:** `./sbta --mcp --setup kiro claude` adds the `sbta` server (`./sbta --mcp`, 30-minute timeout) to `.kiro/settings/mcp.json`, `.mcp.json` and `.claude/settings.json` (`enabledMcpjsonServers`), and keeps other servers. It prints a "Build, Test & Dev Workflow" section: merge it into `AGENTS.md`. The server is named `sbta` in every project.
- **Tools:** prefer the structured tools: `compile`, `test` (`full` for all, `tests` for specific classes), `run`, `clean`, `publish-local`, `projects`, `test-names`, `main-classes`, `dependencies` and `show`. They return JSON, including each compiler problem and each failed test's suite, test and message. After editing Scala 3 sources use `check` (a fast type check without compiling). For symbols use `glob-search` (`kinds` to narrow it, a qualified query such as `com.example.Api.Version*` to scope it), `inspect`, `symbol-location`, `get-symbol-source` (a definition's source, instead of searching files for `def foo` and reading around it) and `get-usages` (every reference, before a rename or signature change, instead of text search). Use `sbt-task` for any other command line (`list-tasks` to find tasks). The javadocs.dev tools (`get_latest_version`, ...) are proxied.
- **Output:** a tool result shows a short output whole, and of a longer one its warnings, errors and last 30 lines. Pass `logFilter`, a regular expression, for the lines you need (for example `tests passed|✗|\[error\]`) rather than running sbt from a shell to grep its output. The whole output is in the result's `logFile`: read or grep that file instead of running the command again.
- **Other builds:** the build tools, `sbt-task` and `list-tasks` take `build`, another sbt build's directory (for example `../<library>`, changed alongside this one, or a scratch build). The same server drives that build's sbt, starting it when needed: don't `cd` there and run `./sbta`.
- **Servers:** start a server or other long-running program with `run-background` (`configuration: "test"` for `AppTest`; `ready`, a regular expression for the line it logs once it listens). It returns once the output matches, with a job id, and the program keeps running without blocking sbt. `jobs` shows each job's last output, and `stop-job` stops one. They all stop when the MCP server exits. Don't start `./sbta` in the background from a shell.
- sbt 2 caches test results: an unchanged test that passed before is skipped, so a run that takes about a second may have run nothing. Use `test` with `full` (or `testFull` through `sbt-task`) when a real run is needed.
- If a call comes back as a lost connection while sbt reloads (after a `build.sbt` change, `reload` or a cross-build), call it again. If the server is unavailable, say so and use `./sbta <command>`. Logs: `project/target/sbta/mcp.log` and `project/target/sbta/boot.log`.
- `--mcp` needs Unix domain sockets (macOS and Linux); on Windows, `sbta.bat` works as sbt without MCP.
- sbt runs as a persistent server, and its environment variables and JVM `-D` properties are set when it starts. Through the tools, pass them as `environment` (`systemProperties`, `env`, `unsetEnv`): sbta sets system properties in the running sbt and reloads the build, and restarts sbt for environment variables. `sbt-task` also takes a command line that starts with `-Dkey=value` options, so a validation command from `AGENTS.md` such as `-Dnative=false "Test / compile; testFull"` works as written (sbta 0.0.13 and later): the options become `systemProperties`. Both stay in effect for later calls, and the result's `note` says what sbta did. Without the MCP server, stop sbt before the next build so the new process gets the new values:

```bash
./sbta shutdown
```

## Compiler defaults

Use at least:

```scala
scalacOptions ++= Seq(
  "-language:strictEquality",
  "-deprecation",
  "-Werror",
)
```

- `-Werror` makes a non-exhaustive `match` a compile error (`[E029] Pattern Match Exhaustivity Warning`). Handle the missing cases; don't silence the warning with `@unchecked` or a catch-all `case _` that hides new variants.
- Flags that a library requires (Kyo's `-Wvalue-discard`, `-Wnonunit-statement` and `-Wconf:...:error`, for example) add to these defaults and don't replace them. json-paste carried only Kyo's flags, without `-Werror`, so a `match` over `kyo.Structure.Value` that missed `Bytes`, `Instant` and `Duration` compiled with a warning.

When enabling strict equality:

- Derive or define `CanEqual` only for domain types that are intentionally comparable, for example `enum Status derives CanEqual`.
- Do not add a universal `CanEqual[Any, Any]` escape hatch.
- For foreign types without suitable equality evidence, compare a typed identifying property when that preserves the assertion's meaning.

## Dependencies

- Don't declare transitive dependencies explicitly. Explicit dependencies are only the outermost ones the project's code uses directly. Don't repeat a transitive dependency just to pin or synchronize its version. Remove a dependency the code no longer imports.
- If an explicit dependency must use the version supplied by a transitive dependency, use [sbt-tdepver](https://github.com/jamesward/sbt-tdepver).
- **No `zio-direct`** (`zen-of-james`). When a project depends on `dev.zio:zio-direct`, the maintenance routine rewrites every `defer:` block as plain composition (`zen-of-scala` "ZIO Effect Composition" says how) and removes the dependency, on its own branch `claude/remove-zio-direct` and in its own PR labeled `needs-human` (it touches much of the code), so the rolling PR's version bumps still merge. It runs the full validation first. If the rewrite is too big for one run, convert whole files, keep the dependency until the last `defer` is gone, and continue on the same branch in the next run. An `AGENTS.md` exception that only says which zio-direct version to use (for example its newest RC, because it has no stable release) doesn't block the removal: start it, and remove that exception in the removal PR. Only an exception that says to keep zio-direct, with its reason, does.

## New Bootstrap

1. Create `project/build.properties` with an exact stable sbt version:

   ```properties
   sbt.version=<latest stable sbt 2.x version>
   ```

2. Add `sbta` and `sbta.bat` from the latest sbta release in the project root and make `sbta` executable (see "sbta").
3. Create a flat `build.sbt` containing at least:

   ```scala
   name := "<project name>"
   scalaVersion := "<latest stable Scala version>"
   ```

4. Add the compiler defaults described above.
5. Run `./sbta --mcp --setup kiro claude`, merge the section it prints into `AGENTS.md`, and reconnect the MCP client.
6. Add the `skills` MCP server (see "Skills and MCP live in the project"), read the relevant Skills, and apply all remaining project instructions.

## Server Projects

- Add the latest stable sbt-reload plugin:

  ```scala
  addSbtPlugin("com.jamesward" % "sbt-reload" % "<latest stable version>")
  ```

- If the project consumes frontend assets from WebJars, add the latest stable sbt-webjars plugin. Do not add it merely because the server exposes HTTP or serves independently managed static files:

  ```scala
  addSbtPlugin("org.webjars" % "sbt-webjars" % "<latest stable version>")
  ```

- Add the latest stable sbt-native-packager plugin and enable Java application packaging:

  ```scala
  addSbtPlugin("com.github.sbt" % "sbt-native-packager" % "<latest stable version>")
  ```

  ```scala
  enablePlugins(JavaAppPackaging)
  ```

### Web apps

- Style a Scala web app with [tailwind4s](https://github.com/jamesward/tailwind4s), not Node, the Tailwind CLI or Tailwind's browser script. Add the latest stable sbt-tailwind4s plugin, enable it in the project that has the classes, write the classes as `tw"…"`, and serve and link the `public/tailwind.css` it compiles onto the classpath:

  ```scala
  addSbtPlugin("com.jamesward" % "sbt-tailwind4s" % "<latest stable version>")
  ```

  ```scala
  enablePlugins(Tailwind4sPlugin)
  ```

- Write client-side code in Scala with [Scala.js](https://www.scala-js.org/), not JavaScript or TypeScript, in its own `client` project that `enablePlugins(ScalaJSPlugin)` (latest stable `org.scala-js` % `sbt-scalajs`). Use its [WebAssembly backend](https://www.scala-js.org/doc/project/webassembly.html) (`ModuleKind.ESModule` with `withUseWebAssembly(true)`) when the client is dominated by computation in Scala code rather than DOM and JavaScript interop, and it doesn't need `@JSExport` or multiple modules.
- When the server serves a Scala.js client, enable `Tailwind4sPlugin` in both projects, check the client's classes against the server's theme and scan them into the server's stylesheet, as the tailwind4s README's "Scala.js" section shows.
- The maintenance routine doesn't move an existing app's styling or client code to these: it lists the move in the rolling PR's description as an alignment item for the owner.

### Heroku deploys

- Scala servers on Heroku use exactly these buildpacks, in this order: `heroku/jvm`, then [`https://github.com/jamesward/buildpack-scala`](https://github.com/jamesward/buildpack-scala) (Scala Native servers: [`buildpack-scala-native`](https://github.com/jamesward/buildpack-scala-native)). They run the project's `./sbta` (or `./sbt`). For a multi-module build, set the `SBT_PROJECT` config var to the server module. Record the app name, URL and buildpacks in `AGENTS.md`.
- JVM servers exit on `OutOfMemoryError` (`-XX:+ExitOnOutOfMemoryError`), so Heroku restarts the dyno instead of leaving one that can't allocate. `buildpack-scala` adds it to `JAVA_TOOL_OPTIONS`; for other JVM servers (for example Gradle or Maven Spring Boot apps on `heroku/gradle` or `heroku/java`) set the config var `JAVA_TOOL_OPTIONS=-XX:+ExitOnOutOfMemoryError`. Leave JVM memory sizing to `heroku/jvm`'s defaults unless `AGENTS.md` records a reason.
- Config vars reach the build as well as the dynos. A JVM option set for the server in a config var, such as a heap cap in `JAVA_OPTS`, also applies to sbt during the build, so a server that sets one gives the build's sbt its own heap in `.sbtopts` (`-J-Xmx2g`). javadocs' `JAVA_OPTS=-Xmx400m` made its Heroku build run out of heap (jamesward/javadoccentral#275).
- Don't change an app's buildpacks, stack or config vars in the maintenance routine; say in the PR what should change and label it `needs-human`.

### Testcontainers and test-scoped development

- Use Testcontainers for local development and integration tests that need real service dependencies such as databases or queues. Exercise the same production interfaces and repository/service layers; swap only configuration and resource-providing ZIO Layers rather than adding dev branches to production logic.
- Keep Testcontainers libraries, `AppTest`, seed data, unauthenticated dev routes, and test resource layers in `Test` scope (`% Test` dependencies and `src/test/scala`). They must not enter the production classpath or packaged application.
- Pin both the Testcontainers library version and every container image tag. Do not use floating tags such as `latest`, and do not expose fixed host ports unless the test contract requires them.
- Make resource ownership explicit:
  - By default, build the container in `ZLayer.scoped` with `ZIO.acquireRelease`; start and stop it with blocking effects, and keep the layer's scope alive for the full test or development-server lifetime.
  - A deliberately shared container per forked test JVM is valid when startup/migration cost is significant. Document that exception, rely on Testcontainers/Ryuk or an explicit JVM-level owner for container cleanup, and still return per-spec isolated resources from a scoped layer.
  - Close connection pools, drop cloned databases/namespaces, and release other per-spec resources in scope finalizers. Cleanup failures should be logged rather than silently discarded.
- Preserve test isolation under parallel execution. Do not let specs share mutable database/schema state. For databases, prefer a fresh database/schema per spec; when setup is expensive, a migrated template may be prepared once and cloned for each spec. Synchronize only startup or clone operations known to be unsafe in the target Docker environment rather than serializing the whole suite.
- Wrap blocking container, JDBC, and administrative calls in `ZIO.attemptBlocking`. Surface startup failures clearly; do not silently skip Docker-backed tests unless the project explicitly defines and documents an availability gate.
- Fork application/test JVMs when the container lifecycle or JVM options require process isolation, and select separate production and development mains:

  ```scala
  fork := true
  Compile / mainClass := Some("App")
  Test / mainClass := Some("AppTest")
  ```

- Put `AppTest` in `src/test/scala`. It should compose the normal application routes/services with Testcontainer-backed layers and safe dev-only configuration. Run it through Test scope so production `App` remains unchanged:

  ```bash
  ./sbta api/Test/run
  ./sbta '~api/Test/runReload'
  ```

  In a single-module server, use `./sbta Test/run` or a project alias such as `dev` that expands to `~Test/runReload`. Document the exact module commands in `AGENTS.md`. An agent starts the dev server with the `sbta` server's `run-background` (`project`, `configuration: "test"`, and `ready`, the line `AppTest` logs once it listens) and stops it with `stop-job`.

## Library Projects

- Add the latest stable sbt-ci-release plugin and declare semantic versioning:

  ```scala
  addSbtPlugin("com.github.sbt" % "sbt-ci-release" % "<latest stable version>")
  ```

  ```scala
  versionScheme := Some("semver-spec")
  ```

## sbt Plugin Projects

sbt plugins are libraries, so the Library Projects rules apply, plus:

- Build the plugin with sbt's own Scala version, not the newest Scala (see "Compatibility rules for upgrades").
- Test with sbt's scripted framework (`src/sbt-test`), and have CI run `scripted`.
- Plugins cross-built for sbt 1 and sbt 2 run the scripted tests for both, or document in `AGENTS.md` which one they cover. Use `+scripted` in CI and validation: plain `scripted` runs only for the default `pluginCrossBuild / sbtVersion` and silently skips fixtures whose `project/build.properties` pins the other sbt (`Tests skipped in group ...`).

## Code Sample Projects

Samples (`hello-*`, demos) exist to show an API, so keep them small and readable.

- CI validates compilation at least (`Test / compile`), plus tests when there are any.
- Don't publish them. Runs that call paid services are manual and documented in `AGENTS.md`, never part of CI or the maintenance routine.
- Keep the sample current with the library it demonstrates. When that library is renamed or archived, migrate the sample to its successor.

## Maven Central Badge

Every project that publishes an artifact to Maven Central, including libraries and sbt plugins, puts a javadocs.dev badge directly under the title in `README.md`:

```markdown
[![javadocs.dev](https://www.javadocs.dev/<groupId>/<artifactId>/badge.svg)](https://www.javadocs.dev/<groupId>/<artifactId>/latest)
```

- Use the published artifactId including its suffix: `_3` for Scala 3 libraries (for example `com.jamesward/zio-mavencentral_3`), and `_sbt2_3` for sbt 2 plugins (for example `com.jamesward/sbt-reload_sbt2_3`). For plugins cross-built for sbt 1 and sbt 2, use the `_sbt2_3` artifact.
- Check that `https://www.javadocs.dev/<groupId>/<artifactId>/latest` resolves before committing the badge.
- When a build publishes several modules, add one badge per primary published module.

## Validation

After creating or changing the build:

1. When the validation needs environment variables or JVM `-D` properties, pass them to the tools as `environment` (see "sbta"). From a shell, run `./sbta shutdown` first when they changed.
2. Compile main and test sources with the strict compiler options enabled.
3. Run the complete non-metered test suite. If the project needs Docker, start it first (see "Docker for tests" in All Projects). Prefer `testFull` in CI when a guaranteed full sbt 2 test run is required rather than an incremental cached run.
4. For server applications, run `stage` and a minimal startup or health-check smoke test.
5. Keep paid, metered, or destructive integration suites out of the default validation path; gate them explicitly and run them only when requested.
6. Fix all validation failures before declaring the project compliant. If a required check cannot run, document the blocker and the closest successful check.

A typical validation sequence, through the `sbta` server's tools:

1. `compile` with `configuration: "test"`.
2. `test` with `full: true`.
3. For server applications, `sbt-task` with `stage`; for sbt plugins, `sbt-task` with `+scripted`.

Or as one command, through `sbt-task` (with a `logFilter` such as `tests passed|Failed|\[error\]`) or from a shell:

```bash
./sbta shutdown                            # from a shell, when environment variables or -D properties changed
./sbta "Test / compile; testFull; stage"   # server applications
./sbta "Test / compile; testFull"          # libraries and sbt plugins (no `stage`; plugins add `+scripted`)
```

Record the project's exact command in `AGENTS.md` (see "All Projects"). If it's missing, add it in the Align step rather than guessing.

# Maven and Gradle Projects

Maven and Gradle projects follow the same approach as sbt projects: a pinned wrapper, the latest stable versions, strict compilation, Skills from the `skills` MCP server, project-level MCP, and the same Maintenance Routine (`zen-of-maintenance`). The differences:

## Shared

- **Java:** Java 25 LTS, the same as sbt projects, unless `AGENTS.md` records a reason for something else (for example a library that still targets Java 8). Compile with a toolchain or `--release`, never with whatever JDK happens to be installed.
- **Wrappers:** commit the wrapper and keep it current. Use `mvnw`, `mvnw.cmd` and `.mvn/wrapper/` for Maven, and `gradlew`, `gradlew.bat` and `gradle/wrapper/` for Gradle. Commit the POSIX executable bit. Always build through the wrapper. After updating a wrapper, keep the line endings each script was committed with: `./mvnw wrapper:wrapper` writes `mvnw.cmd` with CRLF, and `./gradlew wrapper` writes `gradlew.bat` with LF, so either can show as a whole-file diff. `git diff --ignore-cr-at-eol --stat` shows the real changes. Revert a script whose only change is its line endings (`git checkout -- mvnw.cmd`), and convert one that also changed back to its committed endings (`sed -i 's/\r$//' mvnw.cmd` for LF, `sed -i 's/\r*$/\r/' gradlew.bat` for CRLF). In a cloud session the wrapper's first download of the Maven or Gradle distribution can fail (`wget: Failed to fetch ...-bin.zip`) although `curl` gets the same URL; that is often transient, so run the command again (up to 3 times). If `./mvnw` still fails that way, run the same goals with the system `mvn` (`command -v mvn`; the factory's cloud image has `/opt/maven/bin/mvn`), leave the wrapper files as they are, and say in the PR that the run used the system Maven and which version (`mvn -v`). CI still builds through the wrapper, so its checks cover the wrapper.
- **Strict compilation:** warnings fail the build. For Java, use `-Xlint:all -Werror` (add `-Xlint:-processing` if annotation processors are noisy). For Kotlin, use `allWarningsAsErrors`. Fix deprecations rather than suppressing them.
  - **Old Java targets:** when a library targets an old Java version (for example 8), javac warns that the source/target is obsolete. Add `-Xlint:-options` for that warning only. `--release 8` can fail under `-Werror` when a dependency annotates element types that Java 8 lacks (jspecify's `@NullMarked` on modules, for example). In that case use `-source`/`-target` and record it in `AGENTS.md`. JDK 8's javac also warns `unknown enum constant ElementType.MODULE` for such annotations, and no `-Xlint` option suppresses that. If CI builds on JDK 8, enable `-Werror` only on newer JDKs, through a Maven profile activated on `<jdk>[9,)</jdk>` or a Gradle condition on the toolchain. Verify any Java-target exception with a strict build on every JDK that CI uses before writing it down.
- **MCP:** there is no sbta, so register the javadocs.dev MCP server directly as `javadocs`, and record it in `AGENTS.md`:
  - `.mcp.json` (Claude Code):

    ```json
    { "mcpServers": { "javadocs": { "type": "http", "url": "https://www.javadocs.dev/mcp" } } }
    ```

  - `.claude/settings.json`: `{ "enabledMcpjsonServers": ["javadocs"] }`
  - `.kiro/settings/mcp.json` (Kiro): the same `javadocs` entry, with `"type": "http"` and that URL.
- **Version gotchas:** only plain numeric versions count as releases, optionally with a release qualifier such as `.Final`, `.RELEASE`, `-jre` or `-android`. Treat anything else (`-M1`, `-RC2`, `.dirty`, `-beta`, ...) as unreleased, even when `get_latest_version` or Maven metadata reports it as latest. For example, `com.skillsjars:gradle-plugin` reports `0.1.4.dirty`; the release is `0.1.4`.
- **Spring Boot:** for local development against real services, use `spring-boot-testcontainers` with a test-scoped main (`TestApplication`) run by `./mvnw spring-boot:test-run` or `./gradlew bootTestRun`. This is the Spring equivalent of `AppTest` in "Testcontainers and test-scoped development".

## Maven

- **Versions:** pin every plugin version, including the build defaults (compiler, surefire, jar, install, deploy and so on), and keep shared versions in `<properties>`. Set `<maven.compiler.release>25</maven.compiler.release>` (or the older target `AGENTS.md` records for a library).
- **Wrapper:** update with `./mvnw wrapper:wrapper -Dmaven=<version>`, and keep `mvnw.cmd`'s line endings (see "Wrappers" in Shared). The latest Maven is the latest stable `org.apache.maven:apache-maven`.
- **Compiler:**

  ```xml
  <plugin>
    <artifactId>maven-compiler-plugin</artifactId>
    <version><!-- latest stable --></version>
    <configuration>
      <compilerArgs><arg>-Xlint:all</arg><arg>-Werror</arg></compilerArgs>
    </configuration>
  </plugin>
  ```

- **Validation:** `./mvnw -B -ntp verify`.

## Gradle

- **Build files:** use the Kotlin DSL. When `gradle/libs.versions.toml` exists, versions live there; otherwise they live in the build files.
- **Repositories:** declare them once, in `settings.gradle.kts`, in this order: Google's Maven Central mirror, then Maven Central, then (for plugins only) the Gradle Plugin Portal. Don't put a `repositories` block in `build.gradle.kts`. Without `pluginManagement`, Gradle resolves plugins only from the Plugin Portal, which answers most artifacts with a redirect (HTTP 303) to Maven Central and fails the build when that download fails. The mirror spares Maven Central's rate limit (HTTP 429 on shared cloud IPs); Maven Central serves what the mirror doesn't have yet (a release from the last few hours, which the mirror answers with 404). Gradle only moves to the next repository on a 404, so an unreachable repository still fails the build.

  ```kotlin
  pluginManagement {
      repositories {
          maven("https://maven-central.storage-download.googleapis.com/maven2/") { name = "GoogleMavenCentral" }
          mavenCentral()
          gradlePluginPortal()
      }
  }
  dependencyResolutionManagement {
      repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS
      repositories {
          maven("https://maven-central.storage-download.googleapis.com/maven2/") { name = "GoogleMavenCentral" }
          mavenCentral()
      }
  }
  ```
- **Wrapper:** update with `./gradlew wrapper --gradle-version <version>`, then run `./gradlew wrapper` once more so the wrapper jar and scripts update too, and keep `gradlew.bat`'s line endings (see "Wrappers" in Shared). The current Gradle release is the `version` field of `https://services.gradle.org/versions/current`.
- **Plugins:** try `get_latest_version` first with the plugin's marker-artifact coordinates (groupId `<plugin id>`, artifactId `<plugin id>.gradle.plugin`). Many plugins that look Gradle-Plugin-Portal-only are actually mirrored to Maven Central under that marker artifact, and javadocs.dev resolves them directly with no extra hop. Only when that call fails, fall back to `https://plugins.gradle.org/m2/<plugin id with . as />/<plugin id>.gradle.plugin/maven-metadata.xml`, applying the version gotchas above. The portal answers with a redirect (HTTP 303) for some plugin ids, which itself redirects to the same Maven Central marker artifact and can hit its rate limit (HTTP 429); fetch it with `curl -L`, since without `-L` the output is empty.
- **Toolchain and compiler:**

  ```kotlin
  java { toolchain { languageVersion = JavaLanguageVersion.of(25) } }   // or kotlin { jvmToolchain(25) }
  tasks.withType<JavaCompile> { options.compilerArgs.addAll(listOf("-Xlint:all", "-Werror")) }
  kotlin { compilerOptions { allWarningsAsErrors = true } }               // Kotlin projects
  ```

  Keep the `org.gradle.toolchains.foojay-resolver-convention` plugin in `settings.gradle.kts`, so the toolchain can be downloaded.
- **Validation:** `./gradlew build`.

# Node.js Projects

Node.js projects (a `package.json` with no JVM build) follow the same approach: pinned versions kept current by the Maintenance Routine (`zen-of-maintenance`), CI on every push and PR, and a project `AGENTS.md`. The differences:

- **MCP:** only `skills`. Find versions with `npm view <package> version` (latest stable) and `npm outdated`; use the javadocs tools only if the project has JVM parts.
- **Node version:** the active LTS line. Set `"engines": { "node": "<LTS major>.x" }` in `package.json`: Heroku and other hosts then take the newest patch of that line on each deploy. CI reads the same value with `actions/setup-node` and `node-version-file: package.json`. Move to the next LTS line once it's active LTS (even-numbered majors, from October of their release year) and the tests pass; when the current line reaches end of life, that move is required. A project of another type whose CI runs JavaScript (for example tests of a WebAssembly module in a Blood project) uses the same active LTS major in `actions/setup-node`'s `node-version`, and moves it on the same rule.
- **Dependencies:** pin exact versions in `dependencies` and `devDependencies` (no `^`, `~` or `latest`), commit `package-lock.json`, and install with `npm ci`. To update, set each version to `npm view <package> version` (applying the version gotchas of "Maven and Gradle Projects": no prereleases), run `npm install` to refresh the lockfile, and keep the lockfile's other changes. Update transitive dependencies with `npm update` when `npm audit` reports a fixable issue.
- **Security alerts:** run `npm audit --omit=dev` and fix what it reports through updates. Report anything that needs a breaking major you can't make.
- **Validation:** `npm ci && npm test`, plus starting the server and requesting one endpoint (`PORT=<port> npm start &`, then `curl -fsS http://localhost:<port>/<path>`), with the exact commands in `AGENTS.md`.
- **CI:** the "All Projects" triggers, `actions/setup-node` with `node-version-file: package.json` and `cache: npm`, then `npm ci` and `npm test`.
- **Server deploys:** when a merge to the default branch deploys the service (for example a Heroku app with GitHub auto-deploy), record the app and URL in `AGENTS.md`, and after merging check the production URL with the same request as validation. If it fails, label the PR `needs-human` and say so; don't revert on your own.

# Heroku Buildpack Projects

Classic Heroku buildpacks (`bin/detect`, `bin/compile`, `bin/release`, written in bash), such as `jamesward/buildpack-scala` and `jamesward/buildpack-scala-native`. The differences from other projects:

- **Every merge ships to production.** Apps reference the buildpack's GitHub URL, so the default branch is what every app builds with on its next deploy. A change to `bin/` (or anything it sources) is a behavior change for all of those apps: open it as a PR labeled `needs-human`, never merge it in the maintenance routine. Changes only to CI, tests, fixtures and docs follow the normal merge policy.
- **MCP:** `skills`, and `javadocs` for the test fixtures' versions.
- **Dependencies to keep current:** GitHub Actions versions; the test fixtures' sbt, Scala and plugin versions (the newest stable, the same rules as sbt projects); and any default versions the scripts download (for example an sbt or JDK fallback), which are `bin/` changes.
- **CI:** on push to the default branch and on PRs, with the "All Projects" triggers: ShellCheck (`shellcheck -x --severity=warning`) on every script, plus each smoke test under `test/` that runs without production credentials. Tests that need a heavy toolchain may skip when it's missing, but say so in their output.
- **Validation:** ShellCheck and every smoke test, the same as CI, with the exact commands in `AGENTS.md`. Cloud sessions may lack `shellcheck`: install it with `apt-get install -y shellcheck`. Smoke tests whose fixtures call a system `sbt` (not `./sbta`) can't run there; run the others, and treat CI as the authority for those. Look up fixture versions with the `javadocs` MCP server's `get_latest_version`.
- **Runtime defaults** a buildpack sets for every app (for example `.profile.d` scripts) are documented in its README, can be overridden by a config var, and are covered by a smoke test.

# Blood Projects

[Blood](https://github.com/anomalyco/blood) projects (a `package.blood`, or a `workspace.blood` with its member packages) follow the same approach: the latest stable versions, CI on every push and PR, the Maintenance Routine (`zen-of-maintenance`) and a project `AGENTS.md`. Blood is pre-alpha, with no backward compatibility before 1.0, so any release can break the code: the routine moves to it, fixes what breaks, and follows the stop rule when it can't. The differences:

- **Skills:** the `blood` Skill for the language, `zen-of-james` for design and testing strategy, and this Skill. `AGENTS.md` names all three.
- **One Blood version:** pin the compiler with `toolchain: "X.Y.Z"` in the root `workspace.blood`, or in `package.blood` when there's no workspace. Everything else reads it from there: `blood` switches to the pinned toolchain (downloading it if needed), CI's `setup-blood` action installs it, and so does [buildpack-blood](https://github.com/jamesward/buildpack-blood). Don't repeat the version anywhere else, such as a `BLOOD_VERSION` in a workflow; remove copies like that when aligning. The one exception is the `blood` Skill's version, which the factory keeps equal to the pin.

  The factory's cloud environment runs the version the project pins. Elsewhere, a newer `blood` can refuse a pin below its minimum, and doesn't download a missing toolchain when an agent runs it: in a repo you trust, set `BLOOD_TOOLCHAIN=<pin>` and `BLOOD_TOOLCHAIN_AUTO=1`.
- **The `blood` Skill matches the toolchain.** It comes from a second MCP server, `blood-skill`, [ghskills](https://github.com/jamesward/ghskills), whose URL names Blood's release tag for the pinned version (`v` and the pin), in `.mcp.json` (approved in `.claude/settings.json`) and `.kiro/settings/mcp.json`:

  ```json
  {
    "mcpServers": {
      "skills": { "type": "http", "url": "https://mcp.jamesward.com/" },
      "blood-skill": { "type": "http", "url": "https://ghskills.jamesward.dev/anomalyco/blood/v0.0.25" }
    }
  }
  ```

  It serves the Skill from Blood's own repository at that tag, so every release has one. A tag that doesn't exist answers 404. Change the pin, the `blood-skill` URL and `package.lock` together, in the same commit.
- **Updating Blood** is a code migration, not only a new number: follow "Updating Blood" below.
- **Dependencies:** `.Blood` dependencies (the packages in Blood's own repository) are locked in `package.lock` to the release tag of the pinned version, so they move with the pin ("Updating Blood"). `.Git` dependencies are pinned there too: move each with `blood pkg update <name>` and commit the lockfile.
- **Validation:** `blood pkg fetch`, `blood check`, `blood lint` and `blood test`, plus `blood build` for programs, with the exact commands in `AGENTS.md`. `blood check` and `blood lint` must report nothing. Blood compiles through Clang 16 or newer and links with lld; the factory's cloud environment has them and `blood`.
- **CI:** the "All Projects" triggers, then `sudo apt-get install -y --no-install-recommends clang lld`, `anomalyco/blood/.github/actions/setup-blood` at the tag that matches the pin (`@vX.Y.Z`, with no `version` input, so it installs the pinned toolchain), and the validation commands.
- **Docker-backed tests:** a project whose `package.blood` or `workspace.blood` depends on [blood-testcontainers](https://github.com/jamesward/blood-testcontainers) needs Docker. Its Docker tests return early when no daemon answers, and `blood test` counts them as passed, so start Docker before validating ("Docker for tests" in All Projects) and run `blood test` with `TESTCONTAINERS_REQUIRED=1`, as CI does: tests that use `testcontainers.should_run()` then fail instead of passing without Docker. A test that still checks `testcontainers.available()` is out of date: change it to `should_run()?`.
- **Servers on Heroku** build with buildpack-blood, which ships only the executable.

## Updating Blood

The newest release: `git ls-remote --tags --refs https://github.com/anomalyco/blood 'v*' | sed 's:.*/v::' | grep -E '^[0-9]+\.[0-9]+\.[0-9]+$' | sort -V | tail -1`. If you skip releases, steps 1, 4 and 5 cover each of them. Update libraries before the projects that use them: a project locks a library's `main`, so it gets a library's fix only after that has merged.

1. **Read what changed**, before touching the code. `BLOOD_TOOLCHAIN=local blood toolchain install <new>` installs the new release in `~/.blood/toolchains/v<new>/` (other commands won't download one for an agent). In its `share/` are:
   - `migrations/UPGRADE.md`: the release notes. Read all of "Breaking changes & notes".
   - `migrations/api-diff.txt`: every removed, changed and added function and type.
   - `skill/`: the new `blood` Skill, with `std.sig` and `pkg.sig`, the signatures of the standard library and of Blood's own packages. Follow this one: the session's `blood-skill` server still serves the old version.

   For a skipped release, read these files from its own toolchain, installed the same way, or from its notes at `https://github.com/anomalyco/blood/releases/tag/v<version>`.
2. **Migrate the code** with the new compiler (`export BLOOD_TOOLCHAIN=<new>`):

   ```bash
   blood pkg update                                              # first: the old lockfile doesn't fit the new release
   blood rewrite --to <new> --from <old>                         # shows the changes and prints notes
   blood rewrite --to <new> --from <old> --apply --allow-dirty   # writes them, and moves the toolchain pin
   ```

   The rewrite makes the renames it's sure of. Go through every note it prints: each is a place where something may have been removed or changed. Many are false alarms, since a note goes by the name of a method (`.send`, `.clear`) and not by its type.
3. **Move what goes with the pin**, in the same commit: `package.lock`, the `blood-skill` URL in both MCP configs, and the tag of `setup-blood` in CI. Then search the repo for the old version number. Comments and `AGENTS.md` lines that say "Blood X.Y.Z can't ..." are workarounds: try each without it, and remove it, or change its version if it's still needed.
4. **Look for what the compiler can't see.** `blood check` passing isn't proof that the behavior is the same:
   - **New enum variants.** A `match` with a catch-all arm (`_ =>`, `other =>`) takes them silently. Look up each enum the code matches on in `api-diff.txt`'s "Changed" section, errors above all. (Blood 0.0.24 moved private addresses from `http.RequestError.Connect` to a new `PrivateAddress`, and blood-fetch reported a blocked address as unreachable. Only a test noticed.)
   - **Text.** Code that searches an error's message (`detail.contains("...")`) breaks when the wording changes. Match the variant instead.
   - **Changed defaults, limits and flags** in the notes, including the flags that CI and `AGENTS.md` pass to `blood`.

   Then run the whole validation, Docker-backed tests included ("Docker-backed tests" above). They're the ones that find these.
5. **Replace what Blood now has.** Compare the "Added" section of `api-diff.txt`, `std.sig` and `pkg.sig` with the project's own helpers (encoding, parsing, dates, URLs, JSON, searching, logging) and its dependencies, and with the public API of our own libraries. `blood guide std` and `blood guide packages` explain what's there. The standard library comes first, then Blood's own packages, then our libraries, then our own code.
   - Replace it when the behavior is the same, or better in a way a test shows. When in doubt, compare both in a throwaway test over all the inputs that matter. Then delete the old code and its public name: there's no compatibility to keep. Change the projects that use it to the standard library too, first if they can, so that they don't break when the library merges.
   - Keep ours when it does something Blood's doesn't, and say what in one line of `AGENTS.md` ("Exceptions"), so the next run doesn't look again.
   - **Our libraries only add to Blood's packages.** Where a `pkg/*` package and one of our libraries overlap, ours keeps only what the package lacks. It depends on the package (`source: .Blood`), takes and returns the package's types, and deletes its own copy of them. Its name must differ from the package's, or a project can't depend on both. When the package's version is stricter or looser than ours, look at what that does to real input before dropping ours, and keep a test for it. Then list in the library's `AGENTS.md` ("Exceptions") what stays and why, so the next run can delete each part once Blood has it. Update the projects that use the library right after it's on `main`. Blood wants every indirect permission granted in the project itself: copy the `grants` that `blood pkg update` prints.

# Website Projects

Static websites follow `zen-of-websites` for what is specific to sites: the spec and generated files, contribution triage, publishing, SEO, agent readiness and Lighthouse. Everything in this Skill about the rolling PR, merging, escalation and steps 8 and 9 still applies. Their `AGENTS.md` names both Skills.
