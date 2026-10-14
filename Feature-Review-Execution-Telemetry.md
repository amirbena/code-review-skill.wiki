# Feature: Review Execution Telemetry

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

Defines a small, machine-readable, **purely observational** record of what
one review run actually inspected and executed: which review stages
completed, which files were read, how many symbols and repository-
intelligence expansions were performed, which runtime validations ran (and
how), whether a large PR was partitioned, and best-effort stage timing.
Each metric has an explicit *unavailable* state, so "not tracked" is never
confused with "zero".

## Why it exists

A reader of a finished review otherwise cannot tell whether it looked at
three files or three hundred, whether expansion ever fired, or whether a
runtime validation ran or was skipped.

## When it applies

Not a review option and not something a reviewer turns on. It is a
repository-development design record: a metric catalog, a JSON Schema and a
test-only reference model. It is **not packaged** into either Skill archive
and is not wired into a packaged Skill runbook or policy today.

## How it works

Telemetry is assembled *from* observations a review already makes; it never
feeds back into the review that produced them.

- **Never decision-affecting.** It has no effect on findings, severity,
  confidence, suppression or the decision, and is never attached to a
  finding. A test pins this: the same findings yield the same decision with
  and without a telemetry record.
- **Not the same as coverage.** `stages_completed` is descriptive only. The
  decision-affecting coverage concept (which can produce `REVIEW
  INCOMPLETE`) is owned separately by the stopping-criteria policy.
- **Deliberately not collected:** token usage or cost, prompt/response text,
  finding counts or the decision, reviewer/author identity or other PII,
  repository names, benchmark match outcomes, and cross-review trend data.

## Three different kinds of signal

| Signal | Answers | Can it change a live review? |
|---|---|---|
| **Review-time evidence** (code, context, runtime validation) | Is this finding supported? | Yes — it is what findings are reasoned from |
| **Observational telemetry** (this page) | What did the review touch? | Never |
| **Benchmark ground truth** ([[Benchmark-Testing]]) | Was the reviewer *right* against known cases? | Never edits a live review; it evaluates the Skill against a fixed corpus |

**Telemetry ≠ ground truth.** A review can have complete telemetry and still
be wrong, and a benchmark case can be evaluated with no telemetry at all.
Neither substitutes for the other.

## Product-layer boundary

Historical analytics exports and repository-scoped learning are an explicit
**product-layer boundary outside this Skill**: they need persisted,
cross-invocation history, which an invocation-scoped Skill does not have.
The decision is recorded in the architecture model's "Product-layer
boundary decision" addendum (linked below).

## Related features

- [[Benchmark-Testing]] — the ground-truth side of the boundary above.
- [[Feature-Runtime-Validation-Evidence]] — runtime validations are one of
  the things telemetry records.

## Canonical references

- [`docs/review-telemetry/review-execution-telemetry-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/review-telemetry/review-execution-telemetry-model.md) — metric catalog, guarantee, unavailable-state rules.
- [`docs/review-telemetry/review-execution-telemetry.schema.json`](https://github.com/amirbena/code-review-skill/blob/main/docs/review-telemetry/review-execution-telemetry.schema.json) — the exact record shape.
- [`docs/benchmark-measurement-architecture/`](https://github.com/amirbena/code-review-skill/tree/main/docs/benchmark-measurement-architecture) — where telemetry sits among the measurement layers, and the product-layer boundary decision.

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
