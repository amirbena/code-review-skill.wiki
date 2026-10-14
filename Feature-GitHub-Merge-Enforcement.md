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
  GitHub App would need a Checks API follow-up.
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

---

## Wiki Page Map

| Page | What it covers |
|---|---|
| [[Home]] | Wiki entry point: what the two Skills are and where to go next. |
| [[Getting-Started]] | First steps to package and run either Skill. |
| [[Choosing-a-Review-Skill]] | How to decide between `local-code-review` and `github-pr-review`. |
| [[How-the-Review-Model-Works]] | Concept-level walkthrough of the review pipeline shared by both Skills. |
| [[Architecture-Overview]] | Entry point to the architecture: the review, reliability, and distribution planes. |
| [[Shared-Review-Engine]] | The common kernel both Skills use, and the chain from Review Target to Decision. |
| [[Local-Code-Review-Architecture]] | How a local Git review flows and what is specific to local mode. |
| [[GitHub-PR-Review-Architecture]] | How a PR review flows, reviewed-SHA binding, and the publication boundary. |
| [[Capabilities]] | What capabilities are, how they extend the engine, and what is declarative vs. enforced. |
| [[Reliability-and-Benchmarks]] | Deterministic tests versus the LLM benchmark, and where each sits. |
| [[Specialist-Depth-Review]] | When and how a review goes deeper than its base pass. |
| [[Local-Code-Review-Guide]] | Usage guide for reviewing local, not-yet-PR'd Git changes. |
| [[GitHub-PR-Review-Guide]] | Usage guide for reviewing an existing GitHub Pull Request. |
| [[Review-Context-and-Existing-Evidence]] | How optional requirements/context and prior review evidence are supplied. |
| [[Feature-Pages]] | Index of per-feature capability pages and their shared template. |
| [[Feature-Code-Hygiene-Review]] | How a review flags stale issue-tracker comments and unclear variable names as non-blocking observations, and what it deliberately leaves alone. |
| [[Feature-Dependency-Tree-Inspection]] | How a review can use your build tool's own Base and Head dependency tree as evidence, and why bad output is a gap, never a finding. |
| [[Feature-Deployment-and-Infrastructure-Review]] | How a review goes deeper on deployment and infrastructure changes, what evidence it uses, and why it never guarantees deployment success. |
| [[Feature-Delta-Re-Review]] | How a re-review scopes itself to only what changed since the last pass. |
| [[Feature-GitHub-Publication-and-Authorization]] | What a PR review publishes to GitHub and under what authority. |
| [[Feature-GitHub-Merge-Enforcement]] | When a review's status can be made a required merge check, and why a review never does that on its own. |
| [[Feature-Human-Style-Review-Output]] | The senior-engineer-voice prose summary output option. |
| [[Feature-Human-Reasoning-Checkpoint]] | Why a review may end with questions for you even when it found no defect, and what they are not. |
| [[Feature-Multi-Repository-Review-Target]] | Composing an explicit, caller-named list of local repositories into one combined Review Target. |
| [[Feature-Relationship-Aware-Context]] | How a review follows a change to its callers, implementers, and tests, and discloses what it could not resolve. |
| [[Feature-Rendered-UI-Inspection]] | How a review can look at the actually rendered page for a UI change, what it may ask you, and what it never does. |
| [[Feature-Requirement-Coverage]] | How supplied requirements are checked and reported as covered or not. |
| [[Feature-Review-Execution-Telemetry]] | What a review records about what it inspected, and why that is not benchmark ground truth. |
| [[Feature-Runtime-Validation-Evidence]] | How a review can execute commands or reproductions as evidence. |
| [[Severity-and-Decision-Model]] | The P0/P1/P2 severity levels and how the merge decision is derived. |
| [[Packaging-and-Portability]] | How the Skills go from source repository to a standalone archive. |
| [[Development-Workflow]] | Contributor guide for working on this repository itself. |
| [[Benchmark-Testing]] | Orientation to this repository's own review-quality benchmark pipeline. |
| [[Repository-Documentation-Map]] | Where each concern's canonical, authoritative source lives. |
| [[AI-Code-Review-Landscape]] | Neutral snapshot comparing this project against other AI code-review products. |
| [[FAQ]] | Short, practical answers to common questions. |
