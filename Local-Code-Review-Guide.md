# Local Code Review Guide

Usage guide for `local-code-review`, grounded in its
[`SKILL.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/SKILL.md)
and
[README](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/README.md).
This page is explanatory — the linked files are the contract.

## What it reviews

The four local Git repository-state categories, detected separately:
**committed** delta relative to a base, **staged**, **unstaged**, and
**untracked**. No category is silently skipped without saying so in the
report. See
[`policies/repository-state.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/repository-state.md).

## Invoking it

Plain language, no required syntax:

```text
review my local changes before I push
run a local code review of the current diff
review the working tree against PROJECT-1234's acceptance criteria
```

## Before you invoke it: the approval gate

**This Skill must never be invoked automatically.** Every invocation —
the first review *and* every re-review after fixes — requires fresh,
explicit user approval scoped to that one run. A standing preference,
repository policy, or silence never qualifies; getting findings from one
run is never authorization to run it again. Canonical:
[`policies/invocation-approval.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/invocation-approval.md).

## Optional inputs

- **Review context** — requirements, a ticket, an ADR, a plan, or
  acceptance criteria, textual or a Jira/GitHub Issue reference. Focuses
  attention; never widens the review target. See
  [[Review-Context-and-Existing-Evidence]].
- **An associated PR reference** — reconciles the local delta against
  that PR's prior findings and settled decisions as Existing Review
  Evidence. The local delta always stays the target.
- **`include_fix_prompt`** (default `false`) — appends a coding-agent-ready
  implementation prompt to a qualifying finding. Output-only; never
  changes severity or the decision. See
  [`docs/features/fix-prompt.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/fix-prompt.md).
- **`human_review_output`** (default `false`, natural language, no flag) —
  a concise senior-engineer voice for the summary only. See
  [`docs/features/human-review-output.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/human-review-output.md).

## What you get back

One structured report: a Result line, what changed, optional context
sections, Findings (P0/P1/P2, omitted when empty), and a mechanically
derived `REVIEW CLEAN` / `CHANGES REQUIRED` decision. Machine detail
(SHAs, per-category counts) sits in a trailing metadata block, never
ahead of the human-facing review. Full shape:
[`templates/local-review-report.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/templates/local-review-report.md).

A finding that a domain-specific deepening capability contributed (for
example database or performance deepening) may carry an optional
capability label — a provenance annotation only, never a second severity
scale or a separate verdict. See [[Specialist-Depth-Review]].

When the review considers running a repository-declared test/lint
command, check the `Validation` section for whether it actually
`executed`/`failed`/`skipped`/`unavailable`, and its `sandbox` or
`trusted-host` provenance if it ran — see
[[Feature-Runtime-Validation-Evidence]].

## What it never does

- Never edits files, commits, pushes, rebases, or creates branches.
- Never touches GitHub, even when a PR reference is supplied — reading
  PR context is read-only and never becomes publication.
- Never assumes a prior approval covers this invocation.
- Ships no "max loop" or re-review-count setting — that's an
  orchestration concern outside the Skill.

## Re-reviewing after a fix

Every re-review needs its own fresh approval — this Skill is stateless
between invocations. Its practical aid is the **staged-delta fingerprint**
short-circuit (recognizing an unchanged staged delta), not a persistent
memory of prior reviews. See
[`runbooks/local-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/runbooks/local-review.md)
for the recommended (not enforced) discipline.

## Related feature pages

At-a-glance pages for capabilities this Skill supports:
[[Feature-Runtime-Validation-Evidence]] ·
[[Feature-Requirement-Coverage]] ·
[[Feature-Human-Style-Review-Output]]. Full catalog: [[Feature-Pages]].

## Full contract

[`SKILL.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/SKILL.md)
is the normative entry point; this guide only summarizes it.
