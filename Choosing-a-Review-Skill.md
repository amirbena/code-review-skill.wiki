# Choosing a Review Skill

A task-oriented decision boundary between `local-code-review` and
`github-pr-review`, grounded in each Skill's own `SKILL.md` and the full
matrix in
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md)
§9.

## Rule of thumb

> No PR yet → `local-code-review`. A PR exists and you are not its
> author → `github-pr-review`.

An implementing Agent never reviews its own PR — see the root
[README](https://github.com/amirbena/code-review-skill/blob/main/README.md#which-skill-should-i-use)
and
[`policies/review-orchestration-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/policies/review-orchestration-policy.md).

## By situation

| Your situation | Use |
|---|---|
| You have committed, staged, unstaged, or untracked changes and no PR yet | `local-code-review` |
| You want a coding-agent-ready fix prompt for the findings, locally | `local-code-review` with `include_fix_prompt=true` |
| Someone opened a PR you did not author and you want a report | `github-pr-review` (passive) |
| That same PR, and you want inline comments plus an Approve/Request Changes decision | `github-pr-review` (`ACTIVE` — needs GitHub review permission and a reviewer independent of the PR's author) |
| You want to see exactly what would be published, without writing to GitHub | `github-pr-review` (`SEMI` preview) |
| You are the author of the PR and want feedback | `local-code-review` before opening it; `github-pr-review` can analyze your own PR but never submits a formal Approve/Request Changes on it |
| You want to re-check a PR after a small fix push | `github-pr-review` re-review — see [[Review-Context-and-Existing-Evidence]] |

## Publication modes — where that distinction actually exists

**`local-code-review` has no publication modes.** It always returns one
structured report to the caller. It never publishes anything, never
touches GitHub, and never has an Approve/Request Changes decision — its
decision labels are `REVIEW CLEAN` / `CHANGES REQUIRED`. Do not assume it
can post PR comments; that capability does not exist in this Skill.

**`github-pr-review` has three publication modes on the same analysis:**
`PASSIVE` (the default; returns a report, no mutation), `SEMI` (reports what
would be published, writes nothing), and `ACTIVE` (publishes inline comments
and a summary as one batched review and submits `Approve` / `Request Changes`).
An explicit `ACTIVE` request is itself the authorization; the self-review
boundary, reviewer independence, GitHub permission, and HEAD-freshness checks
still apply. See
[`docs/features/github-review-publication.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/github-review-publication.md).

## Delta / re-review behavior — where it exists

- **`local-code-review` is stateless between invocations.** Each run
  requires fresh, explicit user approval — including every re-review
  after a fix. Its practical re-review aid is the staged-delta
  fingerprint short-circuit (recognizing an unchanged staged delta) and,
  optionally, reconciling an associated PR's prior findings if you supply
  one.
- **`github-pr-review` has SHA-bound delta re-review.** When the same
  reviewer re-reviews a PR and the previously reviewed SHA is known
  reliably, it scopes the new pass to what changed since then, and
  returns `NO NEW DELTA` if nothing changed. See
  [`docs/features/delta-re-review.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/delta-re-review.md).

Do not assume symmetry the repository doesn't have: `local-code-review`
does not have GitHub-posting behavior, and `github-pr-review` does not
have a "staged/unstaged/untracked" category model — that vocabulary is
specific to a local working tree.

## Both Skills, always

- Read-only for your code: neither edits, commits, pushes, or merges.
- Same shared P0/P1/P2 severity model and mechanical blocking rule.
- Same optional review-context model (a ticket, an ADR, an HLD, a plan) —
  see [[Review-Context-and-Existing-Evidence]].
- One reviewer owner per review scope (`REVIEW ALREADY OWNED` otherwise).

Full side-by-side capability matrix:
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md) §9.
