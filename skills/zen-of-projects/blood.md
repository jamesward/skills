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
- **Dependencies:** `.Blood` dependencies (the packages in Blood's own repository) are locked in `package.lock` to the release tag of the pinned version, so they move with the pin ("Updating Blood"). `.Git` dependencies are pinned there too: run `blood pkg fetch`, then move them with `blood pkg update` (no name) and commit the lockfile. With no name it also moves the Git dependencies of your dependencies, which `package.lock` pins too (for example `jose`, locked only because blood-mcp uses it); `blood pkg update <name>` for each direct dependency leaves those where they were. Without the fetch, a fresh checkout's update reports `(prior authority unavailable)` for a dependency with capabilities, so it can't show whether the new commit asks for more. Leave the lockfile alone when `blood pkg update --dry-run` lists only dependencies whose commits since the locked one change what no build reads (`.factory/`, `.claude/`, `.kiro/`, `.mcp.json`, `AGENTS.md`, their own `package.lock`; see them with `git diff --name-only <locked> <head>` in a clone): open no PR for that, so a factory sync in a library doesn't redeploy every server that uses it. They move with the next real change. `flake.lock` isn't a routine dependency: without Nix a routine can't update or check it, so leave it.
- **Validation:** `blood pkg fetch`, `blood check`, `blood lint` and `blood test`, plus `blood build` for programs, with the exact commands in `AGENTS.md`. `blood check` and `blood lint` must report nothing. Blood compiles through Clang 16 or newer and links with lld; the factory's cloud environment has them and `blood`.
- **CI:** the "All Projects" triggers, then `sudo apt-get install -y --no-install-recommends clang lld`, `anomalyco/blood/.github/actions/setup-blood` at the tag that matches the pin (`@vX.Y.Z`, with no `version` input, so it installs the pinned toolchain), `jamesward/better-cache-action@v1` right after it, and the validation commands.
  - **Why the cache.** Blood keeps each test that passed under a key of the compiler, the `BLOOD_*` settings and everything the test reaches, and replays it while that key holds: a change runs only the tests it reaches, and a new release runs them all. It keeps these results and the compiled code in a store tied to the checkout's inode, so a fresh CI clone never finds its own. better-cache-action sets `BLOOD_DB` outside the checkout and caches it with `~/.cache/blood`, keyed by the pin and the commit (blood-html: 96 tests in 45 s became 2 run and 94 replayed in under 1 s). setup-blood's own package cache saves a path Blood no longer uses (anomalyco/blood#12527).
  - **What it replays.** Tests that start processes or use fibers always run; tests that call a network service are replayed until their code changes. Environment variables other than `BLOOD_*` aren't in the key, so a job that sets one (a gated test) takes its own better-cache-action `key`. Locally, a run with a gate's variable set (`GITHTTP_GITHUB=1`) replays the results of a run without it: add `BLOOD_NO_VERDICT_CACHE=1`.
- **Docker-backed tests:** a project whose `package.blood` or `workspace.blood` depends on [blood-testcontainers](https://github.com/jamesward/blood-testcontainers) needs Docker. Its Docker tests return early when no daemon answers, and `blood test` counts them as passed, so start Docker before validating ("Docker for tests" in All Projects) and run `blood test` with `TESTCONTAINERS_REQUIRED=1`, as CI does: tests that use `testcontainers.should_run()` then fail instead of passing without Docker. A test that still checks `testcontainers.available()` is out of date: change it to `should_run()?`.
- **Public API changes don't need human review.** Blood has no compatibility to keep before 1.0, so a PR that changes or removes a public name (a library dropping its copy of what Blood now has, a migration that changes a signature) merges under zen-of-maintenance step 7's rules like any other needed fix, without `needs-human`. Say in the PR description which names changed, and update the managed repos that use them right after it's on `main`.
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
5. **Replace what Blood now has.** This step is part of every move to a new release, not an optional cleanup. Compare all of `std.sig` and `pkg.sig`, not only the "Added" section of `api-diff.txt` (an overlap that an earlier move missed is still an overlap), with the project's own helpers (encoding, parsing, dates, URLs, JSON, searching, logging) and its dependencies, and with the public API of our own libraries. `blood guide std` and `blood guide packages` explain what's there. The standard library comes first, then Blood's own packages, then our libraries, then our own code.
   - Replace it when the behavior is the same, or better in a way a test shows. When in doubt, compare both in a throwaway test over all the inputs that matter. Then delete the old code and its public name: there's no compatibility to keep. Change the projects that use it to the standard library too, first if they can, so that they don't break when the library merges.
   - Keep ours when it does something Blood's doesn't, and say what in one line of `AGENTS.md` ("Exceptions"), so the next run doesn't look again.
   - The PR description lists each overlap found and what was done with it (replaced, or kept with its reason), or says that a comparison of `std.sig` and `pkg.sig` found none.
   - **Our libraries only add to Blood's packages.** Where a `pkg/*` package and one of our libraries overlap, ours keeps only what the package lacks. It depends on the package (`source: .Blood`), takes and returns the package's types, and deletes its own copy of them. Its name must differ from the package's, or a project can't depend on both. When the package's version is stricter or looser than ours, look at what that does to real input before dropping ours, and keep a test for it. Then list in the library's `AGENTS.md` ("Exceptions") what stays and why, so the next run can delete each part once Blood has it. Update the projects that use the library right after it's on `main`. Blood wants every indirect permission granted in the project itself: copy the `grants` that `blood pkg update` prints.

## Updating Blood across projects

When asked to move all the Blood projects to a release ("upgrade all my Blood projects to the latest"), work from the factory's `blood-projects/` directory (`./factory-sync.py --blood` in `jamesward/projects` writes it). Its `AGENTS.md` lists every Blood repo with its local checkout, its pin and the Blood repos it uses, in waves. Each repo is then updated as "Updating Blood" says, with these additions:

1. **Read the releases once.** Install the new release and read step 1's files for it and for every release that any repo skips, before starting on the first repo. If the installed `api-diff.txt` has no entries (a Nix build ships one that says `initial release: no prior baseline`), download the release's own: `gh release download v<new> -R anomalyco/blood -p api-diff.txt`.
2. **Go wave by wave.** A repo starts only once every repo in its "Uses" column has merged its move to the new release, because it locks their `main`. Repos in the same wave don't use each other: give each its own sub-agent, working in its own checkout. Tell each sub-agent to follow "Updating Blood" itself, every step including step 5, rather than a summary of it: a brief that softens a step ("only where it's clear", "list candidates") gets that step skipped in every repo of the wave. Sub-agents often can't read the `skills` MCP server; give them a local checkout of `jamesward/skills` or `https://raw.githubusercontent.com/jamesward/skills/main/skills/zen-of-projects/blood.md`, and the paths of the new release's files from step 1.
3. **In each repo,** fetch the default branch, read its `AGENTS.md`, and work on its rolling `Maintenance:` PR, or open one (zen-of-maintenance steps 1 and 2): the daily routine then builds on the same PR instead of a second one. After `blood pkg update`, check that `package.lock` has the new commit of each Blood repo it uses. Run the full validation and merge as zen-of-maintenance step 7 says: the code migration a release needs counts as the fixes the bump needed.
4. **When a repo can't move**, it's escalated as step 7 says, and the repos that use it, directly or through others, wait. Go on with the rest.
5. **Report** each repo with its PR and whether it merged, was held (and why), or waited for another repo, and the overlaps step 5 found in it.

Where Blood's downloaded toolchains don't run (NixOS), use the installed `blood` with `BLOOD_TOOLCHAIN=local`, and only when `blood --version` is the release you're moving to.
