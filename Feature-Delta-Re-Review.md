# Feature: Delta & SHA-Aware Re-Review

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

When the **same reviewer** re-reviews a PR after a push, and that
reviewer's immediately preceding completed review's exact SHA can be
established reliably, `github-pr-review` scopes the new pass to
`previously reviewed SHA → current PR HEAD`, plus enough surrounding
context to confirm the fix, check for regressions, and re-check the
prior review's assumptions. If the previously reviewed SHA already
equals current HEAD, it returns `NO NEW DELTA` instead of manufacturing
a duplicate review.

## Why it exists

Re-reading an entire large PR after every small fix push is wasteful and
error-prone for the reviewer. Scoping a re-review to the actual delta —
while still re-checking assumptions the fix might have invalidated —
keeps re-review both fast and safe.

## When it applies

**Conditional and automatic** — never requested via a flag. It applies
only when the current authenticated reviewer is the *same identity* as
the immediately preceding completed review, **and** that review's
reviewed SHA resolves to a real commit in the PR's history. A different
reviewer, no prior review, or any ambiguity falls back to a normal full
review — it always fails conservative.

`local-code-review` has no GitHub review history to key off; its
analogues are the staged-delta fingerprint short-circuit and
reconciling an associated PR reference's prior findings (see
[[Review-Context-and-Existing-Evidence]]).

## How it works

Just re-run the review as the same reviewer — the Skill reports which
mode it used: `Review mode: Delta re-review` (with the previous and
current SHAs) or `Review mode: Full review` (with the reason). A delta
re-review **escalates to a full review** whenever the delta materially
changes the implementation, expands scope, invalidates prior
assumptions, or adds substantial new behavior.

## Important options / modes

None to set. A different reviewer inherits PR/repository state and
prior discussion, but never another reviewer's judgment — prior findings
remain investigation evidence, not verified facts. A changed HEAD
re-classifies every prior human finding; an old approval never
authorizes a new HEAD.

## Example

```text
re-review PR #812
```

## Related features

- [[Feature-GitHub-Publication-and-Authorization]] — HEAD-freshness and
  re-approval rules that also govern publication after a delta
  re-review.
- [[Review-Context-and-Existing-Evidence]] — the broader "prior review
  evidence" mechanism this feature specializes for the same-reviewer,
  SHA-bound case.

## Canonical references

- Usage guide: [`docs/features/delta-re-review.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/delta-re-review.md)
- Canonical semantics: [`skills/github-pr-review/policies/reviewer-delta-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/reviewer-delta-review.md) (which commits are covered), [`skills/github-pr-review/policies/stateful-delta-rereview.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/stateful-delta-rereview.md) (prior finding/lifecycle reconciliation)
- Skill guide: [[GitHub-PR-Review-Guide]]
