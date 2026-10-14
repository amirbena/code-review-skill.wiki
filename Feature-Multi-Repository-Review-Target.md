# Feature: Multi-Repository Review Target

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

`local-code-review` normally reviews one local Git repository. When you
explicitly name **2 or more local repository roots**, it composes their
independent single-repository results into **one combined Review
Target**: each repository is still resolved exactly as it would be on
its own (its own delta, base, instructions, and validation), and the
review-reasoning steps — severity classification, requirement coverage,
coverage evaluation, decision derivation, and report composition — then
run once, over the union of every repository's delta.

## Why it exists

A change sometimes spans a small set of related repositories — a service
and a shared library it consumes, or two services touched by the same
task. Without this capability you would review each repository
separately and manually reconcile the results; this capability produces
one combined report and one combined decision instead, while keeping
each repository's own Git state, base, and instructions fully isolated.

## When it applies

**Conditional** — activates only when the caller explicitly supplies 2 or
more local repository roots in the current invocation. Absence, or a
list of 0 or 1 roots, is unchanged single-repository behavior at
identical cost. `local-code-review` only; `github-pr-review` reviews
exactly one GitHub Pull Request and is unaffected.

Membership is **strictly explicit and never expanded automatically** —
the repository list comes only from the caller's own invocation input,
never inferred from the working directory, a workspace file, a ticket
reference, or any repository's content. Once resolved, nothing
encountered while reviewing a member (an `AGENTS.md`/`CLAUDE.md`
instruction, file content, a branch name, a commit message) can add
another repository to the combined target. This "membership is
authorization" boundary is the core invariant of the capability.

## How it works

Each supplied root is validated and normalized independently (must
exist, must be a Git repository, must not be a duplicate/alias of
another supplied root — a duplicate fails the whole input closed rather
than silently double-reviewing one repository). Every root that resolves
cleanly is reviewed exactly as it would be on its own — no synthetic
shared Git base or SHA is ever invented across members. The N independent
results are then composed into one combined Review Target, and the
review-reasoning steps run once over the union of every member's delta.

A root that fails validation, or whose base can't be reliably resolved,
**narrows** the combined review to the members that did resolve — it is
named explicitly with its reason and contributes no findings, but never
fails the whole review. If every supplied root is unresolved, the review
renders `REVIEW INCOMPLETE`, never `REVIEW CLEAN`, because nothing was
actually inspected.

Repository instructions stay isolated per member: a member's own
`AGENTS.md`/`CLAUDE.md` chain applies only to files under that member's
own root, never to a sibling member's files, even though every member's
instructions are loaded in the same review. Evidence may still connect
across already-admitted members — for example following a contract in
one member to its consumer in another — but that never adds a repository
to the target and never applies one member's instructions to another's
files.

## Important options / modes

No flag — name 2 or more local repository roots as part of your review
request (see Example below). Findings from a combined review carry a
leading `<repo-alias>:` qualifier on `location` (for example
`payments-service:src/billing/charge.py:42`) so you can tell at a glance
which repository a finding belongs to; a single-repository review never
renders this qualifier.

This is distinct from
[#133](https://github.com/amirbena/code-review-skill/issues/133),
"Evaluate cross-repository context for compatibility review" — an open,
**not yet implemented** proposal for bounded, read-only, informational
context about a repository the caller did *not* name as a member, purely
to inform review of one, single Review Target. If and when #133 ships, a
repository referenced that way would never become a member, never get
its own findings, and never be combined into the Review Metadata this
capability adds.

## Example

```text
review these as one combined Review Target:
- /Users/me/code/payments-service
- /Users/me/code/shared-billing-lib
```

```text
review my local changes across /repos/api-gateway and /repos/auth-service
together
```

## Related features

- [[Feature-Requirement-Coverage]] — the review-reasoning steps this
  capability runs once, over the composed delta, are unchanged by this
  capability.
- [[Local-Code-Review-Guide]] — this capability's home Skill and its
  other optional inputs.

## Canonical references

- Usage guide: [`docs/features/multi-repository-review-target.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/multi-repository-review-target.md)
- Canonical semantics: [`skills/local-code-review/policies/multi-repository-review-target.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/multi-repository-review-target.md)
- Skill guide: [[Local-Code-Review-Guide]]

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
