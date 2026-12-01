# Runner: Claude Code

Verified against Claude Code 2.1.228.

## Spawn

The `Agent` tool. One story per agent, background so the completion notification
wakes the orchestrator rather than the orchestrator polling.

```
Agent(
  description: "implement <story-id>",
  subagent_type: <adapter Implementer agent>,
  run_in_background: true,
  isolation: "worktree",
  prompt: <the implementer brief>
)
```

Dispatch the adapter's `Implementer agent` and `Verifier` by name. A repo agent in
`.claude/agents/` overrides the user-level one of the same name; if the implementer
is not installed, fall back to `general-purpose` with the full brief. Each agent
runs on its definition's model unless an adapter `Model tiers` entry overrides it
with a model the host is known to route. At the start of an iteration that needs a
verifier, check once that it is dispatchable; if not, stop with `judge
unavailable`, never substituting a fork, a generic agent or a failed dispatch.

## Isolate

`isolation: "worktree"` gives the agent its own worktree, auto-removed if
unchanged; without it implementer and verifier contend for the shared checkout.
**Every subagent that writes git state** gets it, or a brief line to create its own
(`git worktree add <scratch> -b <own branch> <remote>/<base>`), and never enters
another agent's worktree: a filer committing in an implementer's worktree rides that
implementer's next push. Isolation is not the right base: the brief still names the
parent. Keep the implementer and its worktree through verification, remediation and
the final story-state commit.

## Resume warm for remediation

`SendMessage` to the agent's id or name. Its context is warm, so a bounded fix
costs a fraction of a fresh spawn. A new `Agent` call would start cold and is the
wrong tool here.

Do not re-spawn the verifier this way: it must be cold every round. Use a fresh
`Agent` call for each verify pass, including remediation rounds.

## Structured return

Prompt-enforced. State the return template in the brief and reject a
non-conforming return once. There is no schema enforcement on the `Agent` tool
itself in this path.

## Pace

`/loop 20m /story-loop` for interval mode, or `/loop /story-loop` to let the model
self-pace. The loop wakes the same session with context intact; see
[pacing.md](pacing.md).

Do not schedule short wakeups to poll for the implementer. A backgrounded agent
re-invokes the orchestrator on completion, so any wakeup should be a long fallback
heartbeat only (1800s).

Wait on CI the same way: one `Bash` call with `run_in_background: true`, then act
on its exit notification, never repeated checks turns. macOS has no `timeout`, so
the `CI wait` bound is a `SECONDS` loop around a backgrounded watch. Run it from the
main checkout's absolute path: a removed worktree as the working directory makes
the watch fail silently. The recipe below is the GitHub form; on Azure DevOps, poll
the `Get checks` verb in [chain.md](chain.md#forge-verbs) inside the same bound.

```bash
cd <main checkout> || exit 1
gh pr checks <n> --watch --interval 30 >/dev/null 2>&1 & w=$!
SECONDS=0; while kill -0 "$w" 2>/dev/null && [ "$SECONDS" -lt $((<CI wait> * 60)) ]; do sleep 10; done
kill "$w" 2>/dev/null
echo "head $(gh pr view <n> --json headRefOid -q .headRefOid)"; gh pr checks <n>
```

The last line prints the head SHA and the check summary; `gh pr checks` exits 8
while any check is pending, which is the CI cell `pending` past the bound.

## Authorization

Where host or user rules put every git write behind an explicit user command, the
standing grant in [SKILL.md](SKILL.md) is what covers the
implementer's commits and pushes. It does not extend to anything on the forbidden
list, and a subagent that hits one returns `blocked`.
