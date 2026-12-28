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
