# Skills Catalog

On-demand agent skills for domain-specific conventions and workflows. Skills load only when triggered — they are **not** read at startup.

Skills are authored in `skills/` (this repo is the source of truth) and deployed via `./setup.sh` for cross-project use: `~/.config/opencode/skills/` (`deploy-skills`), `~/.agents/skills/` (`deploy-codex-skills`), and additively into `~/.claude/skills/` (`deploy-claude-skills`).

## Available Skills

| Skill | Trigger | What it does |
|-------|---------|-------------|
| `/tdd` | "test-first", "red-green-refactor", integration tests | Guides behavior-focused test-driven development |
| `/grilling` | "grill me", stress-test a plan or decision | Interviews one question at a time, recommended answer first, until the decision tree is settled |
| `/grill-me` | Typed or dictated `/grill-me` | Alias that loads `grilling` |
| `/plan-project` | "create epics", "break down stories", "plan project work" | Creates epics/stories from initiative goals |
| `/git-conventions` | Creating branches, writing commits, opening PRs | Loads branch naming, commit format, PR workflow |
| `/story-loop` | "run the story loop", "work the backlog", "drain the story queue" | Drains a story queue one item per fresh subagent, stacking each PR on the last |

## How Skills Work

- **At startup:** Agent sees only the skill names and one-line descriptions above
- **When triggered:** Agent loads the full SKILL.md + bundled reference files for that skill

See [docs/skills-format.md](../docs/skills-format.md) for the skill file format convention.
