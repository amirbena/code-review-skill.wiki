# Review Outcomes and Incomplete Coverage

How to read the result of a review: which outcomes exist, what each one
does and does not tell you, and why a review can report
`REVIEW INCOMPLETE` even when it found nothing blocking.

This page explains existing behavior. It does not define it — if it ever
conflicts with a linked canonical file, the file wins (see
[[Repository-Documentation-Map]]). Severity itself is covered in
[[Severity-and-Decision-Model]].

## The short version

- A review ends in exactly one **primary outcome**. Severity (P0/P1/P2)
  is an input to that outcome, not the outcome itself.
- **`REVIEW CLEAN` is never inferred from "no blocking findings".** It
  requires *complete coverage* **and** no P0/P1 finding.
- **`REVIEW INCOMPLETE` means "not fully reviewed — do not treat as safe
  to proceed".** It is not a failure verdict and not a defect claim.
- Even `REVIEW CLEAN` is not a guarantee of defect-free code. It states
  that the review reached its defined stopping points and found no
  evidence-backed P0/P1.

## Outcomes at a glance

### Graded outcomes (both Skills)

`local-code-review` and `github-pr-review` rank these three the same way:
`REVIEW INCOMPLETE` > `CHANGES REQUIRED` > `REVIEW CLEAN`.

| Outcome | Means | Complete? | Findings possible? | Safe to treat as "reviewed and clear"? | What to do next |
|---|---|---|---|---|---|
| `REVIEW CLEAN` | Coverage complete, and no P0 and no P1. | Yes | Yes — P2 only | Yes, within the limits of the review's stated scope and evidence | Proceed; consider the P2 findings at your discretion |
| `CHANGES REQUIRED` | Coverage complete, and at least one P0/P1. | Yes | Yes — at least one blocking | No — it is blocking | Fix the P0/P1 findings, then request a fresh review |
| `REVIEW INCOMPLETE` | Coverage did not complete (see below). | **No** | **Yes** — any finding already produced is still reported in full, including blocking ones | **No** | Resolve the named reason(s), then re-run the review |

In `github-pr-review` the same results are worded `Approve` /
`Request Changes` in the GitHub-facing report; `REVIEW INCOMPLETE` is
never rendered as an approving outcome.

### Additional states

These are not verdicts about the code. Each is a different reason the
review did not produce (or did not newly produce) a graded result.

| State | Skill | Means | What to do next |
|---|---|---|---|
| `JIRA CONTEXT UNRESOLVED` | both | A Jira reference was supplied but could not be resolved to context. The Jira-scoped review is **not performed** — nothing is graded and the ticket is never guessed from a key, branch name or PR title. | Fix the Jira access/reference, or re-invoke without a Jira reference for a normal unscoped review |
| `NO NEW DELTA` | `github-pr-review` | The same reviewer already completed a review and the PR HEAD has not moved. No new review is submitted. | Nothing to do until new commits arrive |
| `REVIEW ALREADY OWNED` | both | Another Code Review Agent already owns this scope (local branch or PR), so no competing review is launched. | Use or wait for the owning review |

`REPOSITORY CONTEXT UNAVAILABLE` is not a separate outcome: it is the
*reason* attached to a `REVIEW INCOMPLETE` when a caller required a
repository-backed review and the checkout failed. A self-review never
becomes a skipped review either — there is no `REVIEW SKIPPED`; analysis
still runs and only the formal GitHub event is withheld (see
[[Feature-GitHub-Publication-and-Authorization]]).

### Outcome versus publication (GitHub only)

`github-pr-review` reports its reasoning result separately from what, if
anything, reached GitHub (`Publication mode`, `Decision`, `Mutation`
lines — `SUBMITTED`, `WOULD PUBLISH`, `WITHHELD (reason)`,
`NOT REQUESTED`). A `REVIEW CLEAN` with a withheld approval is a clean
result *and* a non-mutating outcome — never "approved". The optional
status check follows the same rule: `REVIEW INCOMPLETE` never publishes a
green `success` status (see [[Feature-GitHub-Merge-Enforcement]]).

## When a review is incomplete

Coverage is `incomplete` only for one of four **closed** reasons. Reviewer
impatience or a "thin" feeling is not one of them.

1. **A required pass could not be produced** — a tool, worker or
   investigation step the change's depth needs failed, timed out or
   returned unusable output, and the reviewer could not do it directly.
   This includes **required material not loaded in time**: a policy,
   runbook or template the Skill requires (a conditionally loaded file
   whose trigger fired included) that was never loaded, or was loaded only
   *after* the decision it governs.
2. **A partition could not be completed** — for large changes split into
   review units, one unfinished unit makes the whole review incomplete.
3. **The complete Review Target could not be established** — for example
   a paginated file list that could not be exhausted, an inaccessible
   file, or a required checkout that could not be prepared.
4. **A validation run the review depended on** to prove or disprove a
   finding was unavailable or failed, with no other path to the same
   conclusion. An optional validation that was skipped does not count.

Each Skill adds its own concrete instances — for example `github-pr-review`
returns `REVIEW INCOMPLETE` when the PR's changed files cannot be fully
enumerated, when a required repository checkout fails, or when a required
parallel-review dimension is missing; `local-code-review` returns it when
all roots of a multi-repository target are unresolved.

### What incomplete does and does not mean

| Statement | Supported? |
|---|---|
| "No findings" means a clean review | **No.** Clean needs complete coverage too. |
| "No P0/P1 found" means the review is complete | **No.** P0 = 0 and P1 = 0 alone never imply `REVIEW CLEAN`. |
| An incomplete review can still contain findings | **Yes.** They are reported in full; a blocking finding does not become hidden, and `REVIEW INCOMPLETE` simply ranks above `CHANGES REQUIRED`. |
| An incomplete review shows the unreviewed code is defect-free | **No.** It says the opposite: part of the required work was not done. |
| `REVIEW INCOMPLETE` means the review failed or the code is bad | **No.** It is a statement about the review's coverage, not a confirmed defect. A tool failure is not a code defect. |
| A "clean, but coverage incomplete" hybrid exists | **No.** The contracts forbid it; the Metadata `Coverage` line never excuses a clean-looking Result. |
| Reviewer confidence can stand in for missing evidence | **No.** A finding needs the evidence its own policy requires, and incomplete coverage never substitutes for it. |

Not everything unfinished makes a review incomplete. A bounded pass that
reached its own "insufficient evidence, stop here" point is a valid
terminal outcome; unresolved code relationships are disclosed in a
**Context gaps** section instead; and a skipped or inconclusive rendered
inspection is only a `Validation` result. See [[How-the-Review-Model-Works]]
and [[Feature-Rendered-UI-Inspection]].

## Examples

**1. Targeted review, nothing blocking, but not complete** *(illustrative,
modeled on a real review of Issue #792).* A reviewer examines a change,
sees no P0/P1, but a mandatory policy had not been loaded before the
decision it governs, and the staged-delta fingerprint the local runbook
requires had not been recorded. The unloaded required material makes
coverage `incomplete`, so the report says `REVIEW INCOMPLETE` with the
unmet requirement named — not `REVIEW CLEAN`. (The contracts name the
unloaded material as the trigger; they do not list a missing fingerprint as
a trigger of its own.) The absence of
blocking findings is true, but it is not what the user was asking.

**2. Blocking finding plus a gap.** A PR has one P1 and a partition that
could not be finished. The outcome is `REVIEW INCOMPLETE`; the P1 is still
listed in full. Fixing only the P1 is not enough to reach a clean result.

**3. Complete review, P2 only.** Coverage is complete and the tally is
"P0: 0, P1: 0, P2: 3". The outcome is `REVIEW CLEAN` with three
non-blocking suggestions.

**4. Unreadable scope.** A PR exceeds the changed-files API cap and the
full set cannot be recovered from Git data. The review returns
`REVIEW INCOMPLETE` rather than approving or claiming the whole PR was
reviewed.

## What to do next

| If you got… | Do this |
|---|---|
| `REVIEW CLEAN` | Treat it as "no evidence-backed blocking issue within the stated scope", not as a guarantee. Read the Validation and Context gaps sections. |
| `CHANGES REQUIRED` | Fix the P0/P1 findings and request a new review. |
| `REVIEW INCOMPLETE` | Read the named reason(s) and resolve the cause: restore missing repository context or checkout, fix the tool/integration problem, or let required policies load. Then re-run the **full** review. Any findings already reported remain worth acting on. |
| `JIRA CONTEXT UNRESOLVED` | Repair the Jira reference/access, or re-invoke without it. |
| `NO NEW DELTA` | Wait for new commits. |
| `REVIEW ALREADY OWNED` | Use the existing owning review. |

Re-reviewing requires a new run in both Skills: `local-code-review` needs
fresh explicit approval for every invocation (see [[FAQ]]), and
`github-pr-review` revalidates the PR HEAD before it reports or publishes.

## Local versus GitHub

| | `local-code-review` | `github-pr-review` |
|---|---|---|
| Graded outcomes | `REVIEW CLEAN` / `CHANGES REQUIRED` / `REVIEW INCOMPLETE` | Same reasoning results; GitHub-facing wording `Approve` / `Request Changes` |
| Extra states | `JIRA CONTEXT UNRESOLVED`, `REVIEW ALREADY OWNED` | `JIRA CONTEXT UNRESOLVED`, `NO NEW DELTA`, `REVIEW ALREADY OWNED` |
| Publishes anything | Never — the report is returned to the caller | Only in `ACTIVE` mode with independence and a current HEAD; otherwise `PASSIVE`/`SEMI`/`WITHHELD` |
| Skill-specific incomplete causes | Zero resolved roots in a multi-repository target | Missing/truncated PR scope, failed required checkout (`REPOSITORY CONTEXT UNAVAILABLE`), missing required parallel dimension |
| Status check | None | Optional; `REVIEW INCOMPLETE` is never `success` |

## Canonical sources

| Topic | Source |
|---|---|
| Coverage, incomplete triggers, ranking, "never clean" rule | [`shared/policies/review-stopping-criteria.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-stopping-criteria.md) |
| Mechanical clean/blocking decision | [`shared/policies/severity.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/severity.md) |
| Render/submit check against the derived decision | [`shared/policies/verdict-consistency.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/verdict-consistency.md) |
| Local report forms | [`skills/local-code-review/templates/local-review-report.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/templates/local-review-report.md) |
| GitHub final decision, `NO NEW DELTA`, `JIRA CONTEXT UNRESOLVED` | [`skills/github-pr-review/policies/review-output.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-output.md) |
| GitHub incomplete instances | [`pr-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/pr-scope.md), [`repository-checkout.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/repository-checkout.md), [`parallel-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/parallel-review.md) |
| Status mapping | [`skills/github-pr-review/policies/review-status-enforcement.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-status-enforcement.md) |
| Ownership | [`shared/policies/review-ownership.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-ownership.md) |

Related: [[Severity-and-Decision-Model]] · [[How-the-Review-Model-Works]] ·
[[Local-Code-Review-Guide]] · [[GitHub-PR-Review-Guide]] · [[FAQ]]
