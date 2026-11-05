# Severity and Decision Model

One P0/P1/P2 model and one mechanical decision for every Skill. Canonical:
[`skills/review-core/rules/findings.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-core/rules/findings.md).

| Severity | Meaning | Blocks? |
|---|---|---|
| **P0 — Critical** | Unsafe to merge: a serious vulnerability, destructive data loss, a critical correctness failure, a broken production-critical flow. Rare and strongly evidenced. | Yes |
| **P1 — Significant** | Should normally be fixed before approval: a functional bug, a meaningful regression, a concurrency problem, a contract violation, an important missing test around changed behavior. | Yes |
| **P2 — Non-blocking** | A valid improvement that does not block: maintainability, a localized design weakness, a lower-risk test gap. Not for cosmetic noise. | Never |

## The decision

```text
REVIEW INCOMPLETE   if any incompleteness trigger applied
CHANGES REQUIRED    otherwise, if P0 + P1 > 0
REVIEW CLEAN        otherwise
```

- It is a tally, not an impression. P2 findings, however many or however
  strongly worded, never block.
- To change the decision, change a finding's severity on its evidence,
  never the decision itself.
- An incomplete review is never rendered clean.
- A target repository's own instructions can make something a finding;
  they do not set its severity. It blocks only if it meets the P0/P1 bar.
- Mini-skills add findings under this same scale. None adds a severity
  level or changes the rule.

Why a review is incomplete: [[How-the-Review-Model-Works]].
