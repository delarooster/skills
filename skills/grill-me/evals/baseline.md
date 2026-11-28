# grill-me: eval 2026-10-22

Composite **1.4 / 2.0** (needs improvement). Model `gpt-6.1-sol`. Rubric: `/eval` Part 1, scoped to this skill.

## Baseline

| Metric | Value |
|---|---|
| Markdown files | 2 |
| Total lines | 9 |
| SKILL.md lines | 7 |
| Files over 100 lines | none |

## Scores

| Dimension | Weight | Score | Evidence |
|---|---|---|---|
| Directive density | 20% | 0 | Across 13 non-blank, non-heading lines, only 1 is an actionable directive (1/13 = 7.7%). The remaining lines are frontmatter, interface metadata, and source attribution. |
| Contradictions | 20% | 2 | There are 0 conflicting directive pairs. The 2 settings restricting implicit invocation are compatible. |
| Redundancy | 15% | 2 | Of 2 identifiable behavioral concepts—invocation control and interview-based refinement—0 are fully re-explained across multiple files. Repeated description metadata does not constitute a duplicated workflow. |
| Specificity | 20% | 2 | Only 1 directive is available, so the sample is 1 rather than 20. It specifies both the tool and argument, earning 2/2 for specificity despite its unresolved dependency. |
| Coverage | 10% | 0 | The description promises 2 capabilities: a relentless interview and refinement of a plan or design. The body supplies guidance for 0/2; it only delegates to an unavailable "grilling" skill. |
| Token efficiency | 15% | 2 | Across approximately 14 total lines, 1 is an orphaned delegation directive, giving an estimated retained-line ratio of 13/14 = 92.9%. The files contain little padding, although brevity does not compensate for missing implementation. |

## Findings

- **high** `SKILL.md`: The body does not implement the interview or explain how it should sharpen a plan or design. Fix: Add a workflow that solicits the plan, probes assumptions and trade-offs, follows up on unresolved answers, and concludes with concrete revisions and remaining decisions.
- **high** `SKILL.md`: The sole directive depends on a "grilling" skill whose implementation and availability are not established by the supplied files. Fix: Implement the workflow locally, or include the dependency and specify how to resolve it and what to do when it is unavailable.

## Summary

The weighted score is 1.30/2.00: the files are concise and noncontradictory, but the skill needs improvement. Its only behavioral instruction delegates to an unresolved dependency, leaving the advertised interview workflow uncovered.
