# Verify, Merge, Remediate

Step 6 of an iteration. The prohibitions in [orchestrator.md](orchestrator.md) hold
throughout: the orchestrator reads no verdict body.

## Verifier subagent

Optional. If the adapter names one, dispatch it by pull request number with
today's date, in a fresh context every round. If it names none, skip silently and
log `VERDICT: absent`. With `forge: none`, dispatch by branch and parent only if the
verifier supports that; one that needs a PR number (the public `pr-judge`) logs
`VERDICT: absent` with that reason.

**Wait for CI before the first dispatch**, with one background command as in
[orchestrator.md](orchestrator.md), until checks leave pending or `CI wait` passes:
a verifier dispatched at PR-open reports the one gate with real signal as
unverifiable. If checks never appear, dispatch anyway; the absence is a finding.

Read back the return fields, in the verifier definition's order: `VERDICT`,
`HOLD_REASON`, `BLOCKING`, **`ESCALATION`**, `BLOCKERS`, `CONCERN` (optional),
`SUMMARY`, `PATH`. Never open the verdict file. A relative `PATH` resolves against
the directory the verifier ran in. A verifier that takes an output directory writes
into the adapter's `Verdict dir` (read with `adapter-path`); one that writes
`tasks/reviews/pr-<N>.md` where it runs leaves untracked local state, which the
closeout copies into `Verdict archive` or deletes.

**`CONCERN` is a second channel, not a route.** Surface it verbatim whatever the
score, and put it in the log Notes when not `none`. It carries what the scale scores
0 (a pre-existing defect, a fabricated citation), so no score is inflated to be
noticed. A missing line reads as `none`.

## Escalation

If a story or its PR cites an external evaluation as proof, tell the verifier where
it lives and which run; the verifier checks it matches the base and head. Missing
or stale evidence never starts a costly re-run on its own.

The verifier is the sole score authority. It scores each blocking finding 1-10
from direct evidence and returns the maximum as `ESCALATION`, or 0 when nothing
blocks. The orchestrator never recomputes that score. Only a validated
`HOLD_REASON: BLOCKING` enters the table. The adapter's **escalation threshold**
(default **8**) splits that routing:

| Score | Route | Action |
|---|---|---|
| **>= threshold** | HUMAN | Move the story to `5_blocked`, stop the loop, log `escalated :: <score>` with the PR and one-line summary, and surface it as an [operator brief](orchestrator.md#operator-brief). Do not remediate or start the next story |
| **1 <= score < threshold** | AUTO | Bounded remediation below, then continue |

**Route on the number, never on the summary**, and never on your own sense of
severity: you have not read the findings, which is why you are trusted to route
them. No `ESCALATION` field is a non-conforming return: re-request once, then
`blocked :: bad return`.

`HOLD_REASON: EVIDENCE` is not a score route. Move the story to `5_blocked`, log
`blocked :: evidence unavailable`, surface an operator brief, and stop before
remediation or the next story. `MERGE AFTER FIXES` is also outside score routing, and what happens next is
the adapter's `Remediate should-fix`:

| `Remediate should-fix` | Action |
|---|---|
| `off` (default) | Move the story to `5_blocked`, log `blocked :: non-blocking fixes`, surface an operator brief, and stop |
| `on` | Bounded remediation below, on the SHOULD FIX findings, then re-judge with a fresh verifier. A resulting `MERGE` goes to the merge policy; `MERGE AFTER FIXES` after round 2 stops as `off` does |

With a [review list](#review-list), a MERGE AFTER FIXES that would stop under either
row does not stop: it goes on the list and the story is treated as clean.

With `off`, the operator may authorize remediating those findings for that one
story: send the returned `PATH` to the warm implementer, count the round against the
cap of 2, verify fresh. A finding that is only a missing process record may be
accepted as is.

Require `EVIDENCE` with a HOLD verdict, zero blocking count, zero score, and
`BLOCKERS: none`; `BLOCKING` with a HOLD verdict, positive count, positive score,
and a BLOCKERS value other than empty or `none`; and `NONE` with zero count, zero
score, and `BLOCKERS: none` on MERGE or MERGE AFTER FIXES. A missing `CONCERN`
line means `none` and is never grounds to reject a return. Require the returned verdict path
to exist without opening it, resolving a relative `PATH` as above. Reject any other combination once for
correction, then log `blocked :: bad return`.

Escalation never authorizes a merge. It decides only who reads the verdict; the
merge policy decides the rest.

## Review list

Optional adapter field: a file path outside every checkout. With it, the loop asks the
operator nothing below the escalation threshold.

| Event | Without a list | With a list |
|---|---|---|
| `MERGE AFTER FIXES`, score below threshold, not cleared by should-fix remediation | stop, operator brief | treat as clean, append one line |
| A story or repo rule asks the operator to sign off copy, a translation or a migration, and the verifier passed it | stop, ask | take the implementer's default, append one line |

One line per item: `- [ ] <title> ([<id>](<story url>)) | [PR <n>](<pr url>) | <what was accepted> | <verifier summary>`. Mark a
line `RELEASE-RISK` when it could harm production data or users. The list gates the
release, not the loop: every open line for a release is cleared with the operator
before its tag, and a `RELEASE-RISK` line blocks the tag. A listed story still meets
the merge policy on its own terms: `merge-gate` never sees a listed MERGE AFTER FIXES
as `MERGE`, so under `clean-verdict` it waits for a person. Escalation, evidence holds,
exhausted BLOCKING remediation and the authorization boundary still stop the loop.

## Merge

Under `Merge policy: never`, skip this section. Under `clean-verdict`, after the
closeout commit is pushed, first decide whether the head is fresh, from the main
checkout after a fetch:

```bash
"$LS" delta <green-head> <remote>/<base> [<tasks root>]   # none | tasks-only | code
"$LS" fresh <Fresh head> <delta>                          # fresh, or stale :: <reason>
```

`<green-head>` is the last head CI passed on; the tasks root defaults to `tasks/`. `delta` exits 0 for all three
answers and 2 on bad input. `stale` means merge the base into the story branch and
wait for CI on the new head; `fresh` means the green head stands for the merge.

| `Fresh head` | Base gained | Closeout commit (tasks-only) on a green, fresh code head |
|---|---|---|
| `strict` (default) | only `none` is fresh | waits for its own CI run |
| `tasks-delta-ok` | `none` or `tasks-only` is fresh | does not wait: confirm with `"$LS" delta <green-head> <closeout-head>` printing `tasks-only`, and pass `green` as `<ci>` |

Then:

```bash
"$LS" merge-gate <policy> <VERDICT> <BLOCKING> <ESCALATION> <ci> <AC> <forwarded> \
  "$("$LS" categories <story>)" "<Human-only categories>"
```

`forwarded` is `yes` only when every unticked criterion already has its own filed
story; filing it is a filer agent's job, not the orchestrator's pen. On `merge`,
run the forge's merge verb ([chain.md](chain.md)), merge commit only, and start the
log row's Notes with `merged`. On `hold :: <reason>`, leave the pull request open, note
the reason, and continue: a held merge is a human's queue, not a blocked story.

## Remediation rounds

Relay the verifier's `BLOCKERS` value verbatim to the **same** warm implementer. With
no warm one (an earlier run's or a hand-opened PR), spawn a fresh one briefed only on
the findings and the PR number, and say so in the log row. For a should-fix round
send the returned `PATH` instead; the implementer reads it, the orchestrator does not.

At most **2** rounds, blocking findings only (plus SHOULD FIX under `on`). The
implementer never edits the verdict file. Still HOLD after round 2: move the story
to `5_blocked`, log `blocked :: remediation exhausted`, stop. Fresh verifier context
every round: one that sees its prior verdict addressed grades the response, not the code.
