# AGENTS.md

James Ward's Agent Skills (`skills/<name>/SKILL.md`). [`README.md`](README.md) describes the Skills and how users get them. They reach users two ways:

- **SkillsJar:** the Maven build (`pom.xml`) publishes them to Maven Central as `com.jamesward:skills`. Releases are for other users: James Ward's projects and the factory's routines don't use them.
- **Skills over MCP:** [jamesward/mcp](https://github.com/jamesward/mcp), at `https://mcp.jamesward.com/`, checks this repo's `main` branch every minute and serves its `skills/` as `skill://jamesward/skills/<name>/SKILL.md`. If it can't serve a skill (invalid frontmatter, over the size limits), it keeps serving the last good commit, so a broken skill on `main` holds back every later change until it's fixed. `/health` gives the commit it serves.

Merging to `main` is what ships a Skill to the routines in every managed repo, with no release in between. So `main` changes only by PR, apart from the version commits `maven-release-plugin` makes.

When adding, renaming or removing a Skill, update its row in the README's Skills table.

Keep every file in `skills/` under about 40KB. Routines read Skills over MCP, and Claude Code saves a larger result to a file with a 2KB preview instead of showing it (#116: `zen-of-projects` at 75KB; `zen-of-maintenance` at 47.6KB still read inline). A part that only some projects or runs need goes in a file beside the Skill's `SKILL.md`, which lists it and says when to read it (`zen-of-projects`' "Project types", `zen-of-maintenance`'s `incident-routine.md` and `adversarial-review.md`). Keep the moved section's heading, so references by section name still resolve.

## Skills

Follow the `zen-of-projects` Skill.

- For Scala 3 and ZIO code (writing or reviewing it), follow `zen-of-scala`.
- For design, domain modeling, effects and testing strategy, follow `zen-of-james`.

They are this repo's own `skills/` directory (this checkout's version, which can be ahead of `main`), linked as `.kiro/skills` and `.claude/skills` (symlinks to `../skills`). Read the relevant ones before working.

## MCP

The MCP server is `javadocs` (`https://www.javadocs.dev/mcp`), configured in `.kiro/settings/mcp.json` and `.mcp.json` (enabled in `.claude/settings.json`). In Claude Code its tools are deferred: load them with ToolSearch.

## Build, Test & Dev Workflow

Full validation:

```bash
./mvnw -q -B package
```

- The build packages only `skills/`. Check the jar with `unzip -l target/skills-*.jar` after changing it.
- CI also runs a `servable` job: jamesward/mcp's `CheckSkills` loads `skills/` with the MCP server's own code, and fails naming any Skill it can't serve. To run it locally, in a jamesward/mcp checkout: `./sbta "Test/runMain CheckSkills <this repo>/skills"`.
- No tests need Docker or paid services.

## Maintenance routine

`.factory/MAINTENANCE.md`.

## Exceptions

- Agents working here read this checkout's `skills/` through the `.kiro/skills` and `.claude/skills` symlinks. The maintenance routine reads the Skills on `main` from the `skills` MCP server, like every managed repo.
