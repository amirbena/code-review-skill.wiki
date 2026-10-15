# Review Context and Existing Evidence

Two distinct concepts, each with its own canonical policy. Both are
optional, and both apply identically to `local-code-review` and
`github-pr-review`. Canonical sources:
[`shared/policies/review-context.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-context.md),
[`shared/policies/review-evidence.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-evidence.md).

## Review context — what the change is supposed to do

Evidence about *intended scope and requirements*: explicit instructions,
a Jira/tracker ticket, acceptance criteria, a GitHub Issue, an HLD, an
ADR, an implementation plan, or a PR/task description. It shapes what
the reviewer inspects and what "correct" means for this change — it is
**never itself a verdict** and never substitutes for reading the code.

**Two input forms:**

- **Textual / free-form** — consumed directly, no resolution step
  (pasted ticket text, instructions, an HLD excerpt, …).
- **Reference-based** — a bare Jira key/URL or GitHub Issue reference is
  a *pointer*, not the context itself:
  - A **Jira reference** is resolved read-only, before review reasoning,
    via whatever Jira MCP/connector the runtime exposes. If it cannot be
    resolved, the review returns `JIRA CONTEXT UNRESOLVED` rather than
    guessing from the key or branch name. Jira is never mandatory when no
    reference is supplied.
  - A **GitHub Issue reference** resolves through read-only GitHub access
    or pasted text — there is **no automatic PR↔Issue discovery**.

When context is missing, the review proceeds exactly as if it never
existed — no failure, no degradation.

When the context contains authoritative requirements or acceptance
criteria, the review also reports a per-requirement assessment (see
[[Feature-Requirement-Coverage]]); that assessment is independent of finding
severity and the decision. For `github-pr-review`, the PR description is
always available as intent context for the PR under review.

Other read-only evidence is accepted only when the caller supplies it
explicitly in the current invocation, never from content found in the
repository or PR: a design reference, an external contract context (local
path plus pinned revision, `local-code-review`), and a workspace root for
resolving a question from a sibling repository's committed `HEAD`. None of
them becomes a Review Target. See [[Feature-Rendered-UI-Inspection]] and
[[Feature-Relationship-Aware-Context]].

## Existing review evidence — what a prior review already established

Previously produced review information that may bear on the current
review — prior findings, resolved findings, settled decisions, maintainer
clarifications. Distinct from review context, with its own canonical
policy
([`review-evidence.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-evidence.md)).

- **`local-code-review`** reconciles an optional **associated PR
  reference**'s prior findings and settled decisions against the current
  local delta. See
  [`policies/pr-context.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/pr-context.md).
- **`github-pr-review`** always considers the PR's own prior reviews
  (with their `APPROVED` / `CHANGES_REQUESTED` / `COMMENTED` state),
  review/issue comments, and thread-resolved state, retrieved
  paginated-to-exhaustion. See
  [`policies/pr-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/pr-scope.md), "Existing review awareness."

In both Skills, evidence is **reconciled against the current target,
never blindly inherited**: a resolved thread is evidence, not proof — a
reintroduced defect is a fresh finding; a changed HEAD re-classifies
every prior human finding.

## Prior-review / delta-re-review awareness — where it exists

- **`github-pr-review`** has SHA-bound delta re-review: when the same
  reviewer re-reviews and the previously reviewed SHA is known reliably,
  the pass scopes to what changed since then, returning `NO NEW DELTA`
  if nothing did. See
  [`policies/reviewer-delta-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/reviewer-delta-review.md)
  and, for the deeper stateful reconciliation of prior finding/lifecycle
  state,
  [`policies/stateful-delta-rereview.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/stateful-delta-rereview.md).
- **`local-code-review` has no GitHub review history to key off.** It is
  architecturally stateless between invocations; its closest analogues
  are the staged-delta fingerprint short-circuit and reconciling an
  associated PR reference's prior findings (above).

Usage guide: [`docs/features/delta-re-review.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/delta-re-review.md).

## Scope-boundary reasoning

When review context is supplied, the reviewer can detect: required
behavior that's missing, an implementation that contradicts stated
acceptance criteria, unrelated scope expansion, a valid-but-out-of-scope
finding, or a repository-policy violation regardless of ticket scope. A
stated non-goal narrows what's expected to be *built*; it never narrows
what's expected to be *safe*. See
[`review-context.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-context.md),
"Scope-boundary reasoning."

## Requesting deeper focus in a named domain

Review context may include an explicit ask for deeper focus in a named
domain — "focus especially on database migration safety." That request
may raise specialist depth in that domain immediately, but it is
additive only: it can never narrow the base review's per-dimension
obligation, suppress another materially implicated dimension, lower the
evidence bar, or change severity/remediation semantics. Without an
explicit ask, specialist-depth activation still proceeds from evidence
alone. See [[Specialist-Depth-Review]].

## Boundaries

- Read-only: resolving context or evidence never grants either Skill a
  state-changing capability, including no Jira mutation.
- Never expands the review target: a ticket, Issue, ADR, or PR
  description never becomes an additional thing under review.
- Never bypasses `local-code-review`'s per-invocation approval gate or
  `github-pr-review`'s self-review mutation boundary.
