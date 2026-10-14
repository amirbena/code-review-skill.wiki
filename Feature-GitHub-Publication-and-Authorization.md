# Feature: GitHub Publication & Review Authorization

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

Controls what `github-pr-review` publishes to a PR and under what
authority. Review **analysis** is always separate from GitHub
**mutation authority**: the review always runs and produces a
mechanically derived verdict; whether that verdict is *submitted* to
GitHub is governed by one canonical publication mode —
`PASSIVE` / `SEMI` / `ACTIVE`.

| Publication mode | What gets published |
| --- | --- |
| `PASSIVE` (default) | Nothing — a report is returned to you |
| `SEMI` | Nothing to GitHub — a preview of the exact `ACTIVE` outcome |
| `ACTIVE`, self-review | Informational `COMMENT` + a disclosure line; no formal event |
| `ACTIVE`, external, clean | `APPROVE` (needs reviewer independence + GitHub permission) |
| `ACTIVE`, external, blocking | `REQUEST_CHANGES` (needs reviewer independence + GitHub permission) |

## Why it exists

Publishing to someone else's PR is the highest-stakes action either
Skill can take. Splitting "did the review find anything" from "should
anything be written to GitHub" lets the review run safely by default,
and makes publication an explicit, narrowly-scoped, always-auditable
decision rather than an implicit side effect of asking for a review.

## When it applies

`github-pr-review` only — `local-code-review` never publishes to GitHub,
even when given a PR reference. **Default is `PASSIVE`.** An explicit
`ACTIVE` request is, by itself, sufficient authorization to publish that
review's own outcome — there is no second activation phrase — but it
still requires reviewer independence, GitHub event permission, and a
current (revalidated) reviewed HEAD. Self-review is allowed; formal
`APPROVE` / `REQUEST_CHANGES` is never submitted on the reviewer's own
work in any mode. Ambiguity always fails closed to non-mutating.

## How it works

An active review publishes as **one batched submission** (body + inline
comments + event); an optional machine-readable status/check for the
reviewed SHA, when requested, publishes *before* that submission —
nothing review-owned is published after it. A blocking status may be
published even by a self-review; a `success` status needs the same
`ACTIVE` + independence guarantees as `APPROVE`. Immediately before that
submission, a read-only check re-verifies the `APPROVE`/`REQUEST_CHANGES`
event about to go out still matches the mechanically-derived decision —
see [[Severity-and-Decision-Model]] — and withholds submission on a
mismatch rather than publishing it.

## Important options / modes

- Natural language sets the mode — "just review and tell me what you
  find" (`PASSIVE`), "tell me what would happen, but don't touch GitHub"
  (`SEMI`), "approve if clean, request changes if blocking" (`ACTIVE`).
- The optional machine-readable status/check, and making it a required
  check, are separate, explicitly requested actions — never implied by
  choosing `ACTIVE`.

## Example

```text
review #812; approve if it's clean, request changes if there are
blocking issues
```

## Limitations & safety boundaries

Maximum positive action is **Approve** / a `success` status — this
Skill never merges, enables auto-merge, or deletes branches, and never
changes approval-count rules, stale-review settings, or bypass actors on
branch protection.

## Related features

- [[Feature-Delta-Re-Review]] — HEAD-freshness rules that gate
  publication after a re-review.
- [[Feature-Human-Style-Review-Output]] — presentation of the same
  published verdict; never changes what gets published or to whom.
- [[Feature-GitHub-Merge-Enforcement]] — making the published status a
  required merge check, only on your explicit request.

## Canonical references

- Usage guide: [`docs/features/github-review-publication.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/github-review-publication.md)
- Canonical semantics: [`skills/github-pr-review/policies/review-action-authorization.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-action-authorization.md), [`review-output.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-output.md), [`review-status-enforcement.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-status-enforcement.md)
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
