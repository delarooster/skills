# Skills

A working showcase of the story loop: the skill, agents and guardrails I use every day to ship production software with **Claude Code**, **Codex**, and **OpenCode**, plus the few skills the loop leans on. Write them once, deploy them to every tool.

- **Small context.** Skills load on demand. Only one-line descriptions sit in context at startup.
- **Guardrails.** Git writes need an explicit command. Nothing publishes without approval.
- **Measured.** Instruction changes are scored before and after, not eyeballed.

## Quick start

```bash
git clone https://github.com/delarooster/skills ~/repos/skills
cd ~/repos/skills
./setup.sh      # detects installed tools, prompts per tool (-y to accept all)
./cleanup.sh    # removes only what this repo deployed
```

Clone to `~/repos/skills`: commands reference that path. `./setup.sh help` lists per-tool targets. The rules in `INSTRUCTIONS.md` load at the start of every session.

## What's inside

| Path | Contents |
|---|---|
| `INSTRUCTIONS.md` | Global rules: session start, task tracking, git lockdown |
| `skills/` | On-demand skills (below) |
| `commands/` | `/story-loop`, `/eval` |
| `agents/` | `pr-judge` (independent pull request reviewer), `tidy` (removes finished worktrees after a loop) |
| `docs/` | Process guides, the eval framework, and eval reports |

**Workflow**

| Skill | Purpose |
|---|---|
| `story-loop` | Drain a story queue: fresh subagent per story, stacked PRs, independent verifier |
| `plan-project` | Break goals into epics and stories (the queue `story-loop` drains) |
| `tdd` | Red-green-refactor with behavior-focused tests |
| `grilling` | Stress-test a plan by interviewing you one question at a time |
| `grill-me` | Alias for `grilling`, for when speech-to-text hears either name |
| `git-conventions` | Branch, commit, and PR conventions every implementer follows |

`tdd`, `grilling` and `grill-me` began as [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT; see each `SOURCE.md`) and are adapted for the loop.

## Story loop

```mermaid
flowchart LR
  Q[Story queue] --> I[Fresh subagent implements]
  I --> P[Stacked draft PR]
  P --> J[PR judge builds and tests the exact commit]
  J -->|no blocking findings| R[Ready for human merge]
  J -->|blocking, below threshold| F[Auto-fix, max 2 rounds]
  F --> J
  J -->|at or above threshold| H[Human review]
```

The orchestrator never reads source, diffs, or logs, so its context stays flat across long runs. The judge is independent: it returns an evidence-backed verdict, never a patch.

```bash
bash skills/story-loop/scripts/selftest.sh    # state machine
bash skills/story-loop/scripts/e2e-chain.sh   # end-to-end chain in a throwaway repo
bash skills/story-loop/scripts/anchor-selftest.sh  # anchor checker
```

## Evals

`/eval` scores instruction files on six weighted dimensions: directive density, contradictions, redundancy, specificity, coverage, and token efficiency. Composite is out of 2.00. Reports live in [`docs/evals/`](docs/evals); the story-loop skill went from 1.20 to 1.65.

Framework: [docs/evaluation-framework.md](docs/evaluation-framework.md).

## License

[MIT](LICENSE)
