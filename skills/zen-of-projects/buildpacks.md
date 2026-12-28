# Heroku Buildpack Projects

Classic Heroku buildpacks (`bin/detect`, `bin/compile`, `bin/release`, written in bash), such as `jamesward/buildpack-scala` and `jamesward/buildpack-scala-native`. The differences from other projects:

- **Every merge ships to production.** Apps reference the buildpack's GitHub URL, so the default branch is what every app builds with on its next deploy. A change to `bin/` (or anything it sources) is a behavior change for all of those apps: open it as a PR labeled `needs-human`, never merge it in the maintenance routine. Changes only to CI, tests, fixtures and docs follow the normal merge policy.
- **MCP:** `skills`, and `javadocs` for the test fixtures' versions.
- **Dependencies to keep current:** GitHub Actions versions; the test fixtures' sbt, Scala and plugin versions (the newest stable, the same rules as sbt projects); and any default versions the scripts download (for example an sbt or JDK fallback), which are `bin/` changes.
- **CI:** on push to the default branch and on PRs, with the "All Projects" triggers: ShellCheck (`shellcheck -x --severity=warning`) on every script, plus each smoke test under `test/` that runs without production credentials. Tests that need a heavy toolchain may skip when it's missing, but say so in their output.
- **Validation:** ShellCheck and every smoke test, the same as CI, with the exact commands in `AGENTS.md`. Cloud sessions may lack `shellcheck`: install it with `apt-get install -y shellcheck`. Smoke tests whose fixtures call a system `sbt` (not `./sbta`) can't run there; run the others, and treat CI as the authority for those. Look up fixture versions with the `javadocs` MCP server's `get_latest_version`.
- **Runtime defaults** a buildpack sets for every app (for example `.profile.d` scripts) are documented in its README, can be overridden by a config var, and are covered by a smoke test.
