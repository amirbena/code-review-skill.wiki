# Severity and Decision Model

The P0/P1/P2 model and the mechanical decision derivation, identical in
both Skills. Canonical:
[`shared/policies/severity.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/severity.md).

## The three severities

| Severity | Meaning | Blocks? |
|---|---|---|
| **P0 — Critical** | Unsafe to merge: a serious security vulnerability, destructive data loss, a critical correctness failure, a broken production-critical flow. Should be rare and strongly evidence-backed. | Yes |
| **P1 — Significant** | Should normally be corrected before approval: a functional bug, a meaningful regression, a concurrency problem, a contract violation, an important missing test around changed behavior. | Yes |
| **P2 — Non-Blocking** | A valid engineering improvement that doesn't independently block approval: maintainability, a localized design weakness, a lower-risk test gap. Must not be used for purely cosmetic/stylistic noise. | No — never, regardless of how strongly recommended |

## Decision derivation is mechanical, not judgment

```text
blocking_findings = { f in findings : severity(f) in {P0, P1} }

blocking_findings is empty      → clean/approved decision
blocking_findings is non-empty  → blocking decision
```

- **`local-code-review`**: `REVIEW CLEAN` / `CHANGES REQUIRED`.
- **`github-pr-review`**: `Approve` / `Request Changes`.

The derivation is an explicit tally, not an impression: before a decision
is rendered, the finalized finding set is counted by severity (for example
"P0: 0, P1: 1"). Only the P0 and P1 counts feed the decision; the P2 count
and the total number of findings never do.

There is no reviewer discretion in this step. A P2 finding never
produces a blocking decision by itself, no matter how many exist or how
strongly worded. Conversely, a finding that actually warrants blocking
must be classified P0 or P1 — the derivation is never bent to match a
felt urgency.

This derivation runs exactly once, after the finding set is finalized,
and produces exactly one decision value everywhere it's rendered — a
report never shows a provisional decision later "corrected."

## The verdict is checked again before it's ever shown

Deriving the decision once is not the last safeguard. Immediately before
that decision is rendered into a report, or — in `github-pr-review`
`ACTIVE` mode — submitted as a GitHub review event, a separate read-only
comparator checks that the signal about to go out still matches the
mechanically-derived decision above. It never derives a second decision
of its own and never overrides, corrects, or "fixes up" the one already
derived — it only compares. If it finds a mismatch, the inconsistent
render or submission is withheld, and an internal-consistency failure is
reported in its place, rather than letting a wrong verdict reach the
reader. Canonical:
[`shared/policies/verdict-consistency.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/verdict-consistency.md).

## Repository conventions don't set severity

A target repository's own instructions (`AGENTS.md`, `CLAUDE.md`, or
other local convention) may legitimately make something a finding. They
never, by themselves, determine that finding's severity. A
convention-sourced finding is classified under the same P0/P1/P2
definitions as any other finding — it blocks only when it independently
meets the P0/P1 bar, never merely because a repository states it
emphatically ("must", "never", "always").

## An incomplete review never renders as clean

The mechanical derivation above assumes the review reached complete
coverage. When
[`review-stopping-criteria.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-stopping-criteria.md)
determines coverage was incomplete, the review's top-level rendered
outcome is `REVIEW INCOMPLETE` instead — findings
already gathered are still reported in full, but the outcome is never
mistaken for a clean one. Every outcome, what triggers it, and what to do
next: [[Review-Outcomes-and-Incomplete-Coverage]].

## One severity model, both Skills

Neither Skill defines its own copy of this model — both reference
`shared/policies/severity.md` directly, so a P1 in a local review and a
P1 in a GitHub PR review mean exactly the same thing.
