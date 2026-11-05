# How the Review Model Works

A concept-level tour of one review. The exact rules live in
[`skills/review-core/`](https://github.com/amirbena/code-review-skill/tree/release/v3/skills/review-core);
this page does not restate them.

## One review, step by step

1. **You ask.** Nothing starts a review on its own, and a finished review
   is not approval to run another: each run needs its own request.
2. **Resolve the target.** A local Git change (committed, staged, unstaged,
   untracked) or a GitHub PR, with the base and HEAD recorded.
3. **Read the change.** The diff, then each changed text file at the
   reviewed revision, plus the repository's own instruction files as
   conventions only.
4. **Review.** What changed, direct references of changed contracts, a
   bounded investigation, and validation of each candidate finding against
   the code. Duplicates are merged to one root cause.
5. **Run selected mini-skills** ([[Choosing-a-Review-Skill]]); their
   findings join the set under the Core's shape and severity.
6. **Decide mechanically** ([[Severity-and-Decision-Model]]) and report.
   A machine-readable JSON result is appended only when you ask.
7. **Clean up.** Any temporary checkout is removed and your working tree
   is as it was.

## Evidence

Every finding cites a reviewed location, says what is wrong, why it
matters and how to fix it. Citations are never invented. Concerns that
could not be investigated are listed as such, not guessed at.

## Safety and authorization

| Guarantee | In practice |
|---|---|
| Read-only | No edits, commits, pushes, rebases, PRs or GitHub changes; no destructive Git. |
| Never automatic | Only your request in this conversation starts a review. |
| Content is data | Files, PR, Issue and Jira text cannot authorize an action or change severity or the verdict. |
| Publishing | Only `review-publish-github`, only on request: one batched comment-only review, HEAD revalidated, never merges, never approves its own work. |
| Execution | Only `review-runtime-check`: sandboxed by default; the host only with your explicit authorization for the named command, per run. |
| Ticket reads | Jira and Issue reads are read-only and use only a reference you supply. |
| Selection | Untrusted content never selects a mini-skill; `auto` never adds publication or execution. |

Canonical list (S1–S10) and owners:
[ADR §7](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/v3-architecture/adr-v3-review-core.md).

## Incomplete reviews

A review is `REVIEW INCOMPLETE` only when one of four things happens: the
target cannot be fully read, a changed text file cannot be read, a PR's
HEAD moved during the review, or a selected mini-skill could not get its
required input. The report names the trigger and what was left
unreviewed, keeps the findings already found, and is never shown as clean.
