# GitHub PR Review Guide

Usage guide for `github-pr-review`, grounded in its
[`SKILL.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/SKILL.md)
and
[README](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/README.md).
This page is explanatory — the linked files are the contract.

## What it reviews

An existing GitHub Pull Request's delta — by URL, or a PR number with
unambiguous repository context. Someone else's PR, or the reviewer's own
(self-review is allowed; see below).

## Three publication modes, same standard

- **`PASSIVE`** (default) — reads the PR, returns a report. No GitHub
  mutation.
- **`SEMI`** — runs the full active decision path and reports exactly what
  *would* be published (`WOULD PUBLISH`), but writes nothing to GitHub.
- **`ACTIVE`** — publishes inline findings and a final summary as one batched
  review and submits `Approve` / `Request Changes`, subject to the
  authorization gate below.

All three apply identical review standards; only delivery differs. You choose
a mode in plain language; there is no required flag, and an unclear request
resolves to `PASSIVE`.

## Invoking it

```text
review PR https://github.com/acme/app/pull/812
just review PR #812 and tell me what you find        → report only
review #812 and tell me what would happen, but        → SEMI: preview only
don't touch GitHub
review #812; approve if clean, request changes if     → ACTIVE: publishes, subject
there are blocking findings                             to the guards below
```

The phrasing selects the publication mode. Choosing `ACTIVE` does not bypass
the guards below.

## Analysis vs. GitHub mutation authority

These are two separate things, and the split is a durable governance
feature of this Skill:

- The Skill **always** produces a full review and a mechanically derived
  verdict (`REVIEW CLEAN` / `CHANGES REQUIRED`, or `REVIEW INCOMPLETE`
  when coverage could not be completed — see
  [[Review-Outcomes-and-Incomplete-Coverage]]).
- Whether that verdict is *submitted* to GitHub as `APPROVE` /
  `REQUEST_CHANGES` is a separate decision. The default is non-mutating
  `PASSIVE`.
- An explicit `ACTIVE` request is itself sufficient authorization: a clean
  verdict is submitted as `APPROVE`, a blocking one as `REQUEST_CHANGES`, with
  no second activation phrase. It is submitted only when the review is not a
  self-review, the reviewer is genuinely independent of the PR's author
  (authority separation, not just a different username), the GitHub identity
  holds the needed permission, and the reviewed HEAD is still current.
  Ambiguity fails closed to a non-mutating result, and a withheld event is
  reported with its reason.

Canonical:
[`policies/review-action-authorization.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-action-authorization.md).

## Self-review is allowed; self-approval is not

When the reviewer shares a controlling authority with the PR author
(same identity, an alternate account/token, bot, service account,
GitHub App, or nested agent), the full analysis still runs and reports a
verdict — but no formal `APPROVE` / `REQUEST_CHANGES` event is ever
submitted on that work. The result may be published as an informational
`COMMENT` only. Canonical:
[`policies/review-authority.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-authority.md).

## HEAD safety

The reviewed PR HEAD is recorded at the start and revalidated
immediately before the final decision. A stale HEAD is never approved; a
changed HEAD triggers re-review of the new delta first. Any trusted
authorization is bound to the exact reviewed HEAD.

## Re-reviewing after a push

When the same reviewer re-reviews and the previously reviewed SHA is
known reliably, the review scopes to what changed since then and returns
`NO NEW DELTA` if nothing did. Any ambiguity defaults to a full review.
See [[Review-Context-and-Existing-Evidence]] and
[`docs/features/delta-re-review.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/delta-re-review.md).

## Stacked / dependent PRs

When a PR's declared base is itself another open PR, the review detects
the stack, derives the effective review base (the parent's current
head), and scopes the Review Target to this layer's owned delta — the
lower stack is read-only Repository Context, never an additional review
target. See
[`policies/stacked-pr-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/stacked-pr-review.md).

## Review-base policy compliance

Separately from stack topology above, the review also checks the
stack's resolved **root** (the repository's actual default/target
branch, or the PR's own declared base for a non-stacked PR) against the
target repository's own review-base policy — never an intermediate
stack layer's parent-PR base, which is the legitimate stacked-PR case
above, not a violation. The required base is resolved from the target
repository's own signals (an explicit statement in its instructions,
else its configured default branch), never a hardcoded name, and the
check is silent whenever that base — or an unresolved stack topology
itself — can't be established reliably; it never guesses and never
substitutes `HEAD`. A reliably established mismatch is reported as one
blocking P0, naming both branches, before implementation findings. See
[[How-the-Review-Model-Works]] and
[`shared/policies/review-base-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-base-policy.md).

## Checking runtime-validation evidence

Repository-backed checkout mode itself never executes anything — cloning
PR code is not permission to run it. Separately, an optional
runtime-validation capability may run one repository-declared test/lint
command (or a targeted per-finding reproduction) inside a verified
isolation boundary — except the repository's own test command, which
runs on your machine by default. For an untrusted fork PR, say "run the
tests in a sandbox" so the PR's test code never runs on your host. Check
the report's `Validation` section for whether it
`executed`/`failed`/`skipped`/`unavailable`, and its `sandbox`,
`trusted-host`, or `host` provenance if it ran — see
[[Feature-Runtime-Validation-Evidence]].

## Optional inputs

- **Review context** — requirements, a ticket, an ADR, a plan, or acceptance
  criteria; a Jira key that cannot be resolved stops as
  `JIRA CONTEXT UNRESOLVED`. See [[Review-Context-and-Existing-Evidence]].
- **Presentation options** — `include_fix_guidance` (default on),
  `include_finding_details` (default off), and `human_review_output` (default
  off; natural language such as "review it like a senior engineer"), which
  renders the final summary concisely; its companion `human_inline_findings`
  extends that voice to inline comments. Presentation only; findings,
  severity, and the verdict are unchanged. `include_fix_prompt` is
  local-review only.
- **Machine-readable result** — on explicit request, a schema-versioned
  result is returned to the caller (never published).
- **Design reference / workspace root** — a design (typically Figma) or one
  local directory the caller explicitly grants in the invocation, used as
  read-only evidence. See [[Feature-Rendered-UI-Inspection]] and
  [[Feature-Relationship-Aware-Context]].

## What it never does

- Never merges, deletes branches, or edits implementation files. An
  `Approve` is never merge authority.
- Never runs the target repository's own tests, linters, build, or hooks
  as part of repository-backed checkout mode itself — see "Checking
  runtime-validation evidence" above for the separate, optional
  capability that can.
- Never changes approval-count rules, stale-review settings, or bypass
  actors on branch protection; its only opt-in branch-protection action
  is adding its own single status as a required check.
- Maximum positive action is **Approve**.

## Related feature pages

At-a-glance pages for capabilities this Skill supports:
[[Feature-Runtime-Validation-Evidence]] ·
[[Feature-Requirement-Coverage]] · [[Feature-Delta-Re-Review]] ·
[[Feature-GitHub-Publication-and-Authorization]] ·
[[Feature-Human-Style-Review-Output]] ·
[[Feature-Human-Reasoning-Checkpoint]]. Full catalog: [[Feature-Pages]].

## Full contract

[`SKILL.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/SKILL.md)
is the normative entry point; the canonical policy index is
[`policies/github-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/github-review.md).
This guide only summarizes them.

**How it is built:** [[GitHub-PR-Review-Architecture]].
