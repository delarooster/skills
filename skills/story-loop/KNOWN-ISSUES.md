# Known issues (2026-12-01)

Open findings, one line each, with where the fix lands.

- **DAG parent, two deps:** `parent` stacks on the last-landed one only; the other's branch is missing. `scripts/loop-state.sh:360`
- **Adapter first-run duplicate:** until the adapter PR merges, a fresh checkout opens a second one. `SKILL.md#one-iteration`
- **Lane after a crash:** no rule tears down or releases a `held` lane whose implementer died with `STACK: up`. `teams.md:13`, `teams.md:41`
- **Phase 1 wording:** the brief says open the PR, phase 1 says not to; only the phase line resolves it. `implementer-brief.md#template`, `teams.md:59`
- **Re-verify after a base merge:** nothing requires a fresh verdict on the new head. `teams.md:15`, `verify.md#merge`
- **Worktree removal on Codex and OpenCode:** not in the orchestrator's permitted writes. `runner-codex.md:75`, `runner-opencode.md:41`
- **Unsatisfiable rows trip the blocked stop** though nothing was dispatched. `SKILL.md#stop-conditions`
- **anchor-check root:** defaults to `tasks/stories`; the adapter probes `stories/` first. `scripts/anchor-check.sh:16`
- **`Remediate should-fix: on` row** omits the review-list exception. `verify.md#escalation`
- **Teams stop list** omits `judge unavailable` and sign-offs. `teams.md:19`
- **Native stack conflicts still block:** ambiguous parent, conflicting membership, post-link mismatch. `native-stacks.md:26`, `:38`, `:60`
- **`|` in branch names** is logged as `/`. `scripts/loop-state.sh:421`
- **First row wins:** a re-run story keeps its old outcome; no re-queue procedure. `scripts/loop-state.sh:181`, `:245`
- **Public command** still claims precedence over `INSTRUCTIONS.md` and `commands/git.md`. `commands/story-loop.md:9`

## Observed in live runs

- **zsh `path` is `PATH`:** `while read id deps eff path` breaks every command in the body; use `file`.
- **Pre-stamped review records:** have the reviewer confirm the record matches what it reviewed.
- **Verifier return missing `BLOCKERS`:** re-request once, then `blocked :: bad return`.
