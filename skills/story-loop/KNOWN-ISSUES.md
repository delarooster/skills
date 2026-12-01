# Known issues (2026-12-01)

Open review findings. One line each; the location is where the fix lands.

- **DAG parent with two dependencies.** `parent` stacks on the last-landed dependency only, so the other dependency's branch is missing from the child's tree. `scripts/loop-state.sh:360`
- **Adapter first-run duplicate.** Until the tasks-only adapter pull request merges, a fresh checkout finds no adapter and probes and opens a second one. `SKILL.md#one-iteration`
- **Lane release after a crash.** A `held` line whose implementer crashed with `STACK: up` has no rule for tearing the runtime down or releasing the lane. `teams.md:13`, `teams.md:41`
- **Phase 1 versus the template wording.** The brief says to open the pull request, while the phase 1 text says not to; only the phase line resolves it. `implementer-brief.md#template`, `teams.md:59`
- **Re-verify after merging the base.** When an implementer merges its moved parent or the base into a verified branch, nothing requires a fresh verdict on the new head. `teams.md:15`, `verify.md#merge`
- **Worktree removal on Codex and OpenCode.** The runners make the orchestrator remove worktrees, which is not in the permitted writes. `runner-codex.md:75`, `runner-opencode.md:41`
- **Unsatisfiable-dependency rows count toward the blocked stop.** Two `blocked :: dependency unsatisfiable` rows in a row stop the loop, although nothing was dispatched. `SKILL.md#stop-conditions`, `orchestrator.md#nothing-eligible-is-not-nothing-left`
- **anchor-check's default root.** It defaults to `tasks/stories` while the adapter probes `stories/` first. `scripts/anchor-check.sh:16`, `adapter.md:12`
- **`Remediate should-fix: on` wording drift.** The `on` row says a leftover MERGE AFTER FIXES stops as `off` does, without the review-list exception stated just below it. `verify.md#escalation`
- **Teams stop list.** The loop-wide stops omit `judge unavailable` and operator sign-offs, which the main stop list has. `teams.md:19`, `SKILL.md#stop-conditions`
- **Native stack conflicts still stop.** An unavailable extension or stacks API now skips linking, but an ambiguous parent pull request, a conflicting stack membership or a post-link verification mismatch still logs `blocked :: native stack`. `native-stacks.md:26`, `native-stacks.md:38`, `native-stacks.md:60`
- **Branch names lose `|`.** `append` maps `|` to `/` in every field, so a branch name containing `|` is logged under a different name than git's. `scripts/loop-state.sh:421`
- **First row for an id wins; no re-queue procedure.** `outcome` and dependency resolution read the first row for a story, so a story re-run after a block keeps its old outcome, and no step says how to re-queue one. `scripts/loop-state.sh:181`, `scripts/loop-state.sh:245`
- **The public command names files the skill no longer uses.** `commands/story-loop.md` still says the skill claims precedence over `INSTRUCTIONS.md` and `commands/git.md`. `commands/story-loop.md:9`

## Observed in live runs

- **zsh ties `path` to `PATH`.** A loop such as `while IFS=$'\t' read id deps eff path` over `index` output overwrites `PATH` and breaks every command in the loop body; name the variable `file` or `story`. `SKILL.md#one-iteration`
- **A review record pre-stamped as reviewed.** A per-PR review record (a translation review file, say) can arrive marked reviewed before any review ran; have the reviewer confirm the record matches what it reviewed, never trust the stamp. `verify.md#escalation`
- **A verifier return missing `BLOCKERS`.** Seen in a live run; re-request once, then `blocked :: bad return`, as verify.md already requires. `verify.md#escalation`
