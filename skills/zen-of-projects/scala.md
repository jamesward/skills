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
