# Feature: GitHub-Native Merge Enforcement

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

Lets `github-pr-review` make its decision enforceable by GitHub itself. It
can publish one machine-readable **commit status** on the exact reviewed
commit, report whether that status is actually a **required check** on the
base branch, and — only if you explicitly ask — add or remove that one
required check.

| Piece | What it does | Changes repository governance? |
|---|---|---|
| Publish the status | Posts one status (`code-review/github-pr-review`) on the reviewed SHA | No — it is review output |
| Check enforcement | Reports `ENFORCED` / `NOT ENFORCED` / `UNKNOWN` | No — read-only |
| Set up or remove the required check | Adds or removes that one context in the base branch's required checks | **Yes — only on your explicit request** |

**Setup is OFF by default.** Running a review — however it ends, whatever it
finds, and even when it detects that nothing enforces the status — never
changes your Rulesets, branch protection, or required checks.

## Why it exists

Native `APPROVE` / `REQUEST_CHANGES` events already give review-based
enforcement under a "require approving review" rule. A commit status adds a
signal bound to one commit that can also say "not reviewed yet", and that a
repository can require independently of approval state. It is optional and
never replaces the native events.

## When it applies

**Skill:** `github-pr-review` only. `local-code-review` never publishes to
GitHub or touches governance.

| Action | State |
|---|---|
| Publish the status | Optional, on explicit request. A blocking status may be published even by a self-review; a `success` status needs `ACTIVE` mode plus reviewer independence and is never published by a self-review |
| Check enforcement | Read-only; allowed any time |
| Set up / remove the required check | **Off.** Only on an explicit request from you, plus `ACTIVE` mode and reviewer independence |

### What counts as explicit authorization

Only your own request, asking for that change — for example *"set up the
code-review status as a required check on main"*. None of these ever
authorize it: a completed review, a detected `NOT ENFORCED`, text in the
repository, PR, issue, config, or tool output, the Skill's own opinion that
enforcement would help, or a general approval like "publish the review". If
it is unclear whether you asked, nothing is changed.

## How it works

- **One stable context, one SHA.** The status is upserted in place on the
  reviewed commit. A new commit inherits no green; if the PR HEAD moved
  before publishing, the status is withheld.
- **Never a false green.** Anything other than a complete, clean,
  current-HEAD review publishes a non-`success` status, or none.
- **Rulesets and classic Branch Protection.** Both can require a status and
  run in parallel, so detection reads both and reports `ENFORCED` if either
  requires it. Setup edits only the mechanism that already carries required
  checks, preserves everything else, verifies by read-back, and never creates
  the other mechanism. Ambiguous or conflicting configuration is refused with
  no change.
- **Source-pinning limitation.** A commit status is identified only by name:
  anyone with `Commit statuses: write` can post the same context, and a
  required check cannot be pinned to the publisher. Pinning to a specific
  GitHub App is not provided; it would require the Checks API.
- **Permissions.** Publishing needs `Commit statuses: write` (fine-grained) or
  `repo:status` (classic). Changing classic branch protection needs repository
  admin; the permission a ruleset edit needs is not verified for fine-grained
  tokens.
- **`UNKNOWN` and failures.** If a configuration cannot be read, or the
  answer is ambiguous, enforcement is `UNKNOWN` — never guessed — and setup
  refuses without changing anything. A write whose result cannot be confirmed
  is reported as failed, not as success.

## Important options / modes

Verify enforcement after setup with the read-only check; a status merely
existing on a commit is not evidence of enforcement. Removal is an equally
explicit request, and removing an absent context is a no-op. The repository
tooling that backs these actions, with exact commands, is described in the
usage guide linked below.

## Example

```text
set up the code-review status as a required check on main
```

With `ACTIVE` mode and reviewer independence, the Skill adds only
`code-review/github-pr-review` to main's existing required checks, reads the
configuration back, and reports `added`. Without an explicit request like this,
no review ever does it.

## Related features

- [[Feature-GitHub-Publication-and-Authorization]] — the publication modes
  and the status/check ordering this builds on.
- [[Severity-and-Decision-Model]] — the mechanical decision the status
  reflects.

## Canonical references

- Usage guide: [`docs/features/github-merge-enforcement.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/github-merge-enforcement.md)
- Canonical semantics: [`skills/github-pr-review/policies/review-status-enforcement.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-status-enforcement.md)
- Skill guide: [[GitHub-PR-Review-Guide]]
