# Capabilities

This page explains what a *capability* is in this repository, why capabilities
exist, and how they add to a review without turning into separate reviewers.
Back to [[Architecture-Overview]]; the engine they extend is described in
[[Shared-Review-Engine]].

## Why capabilities exist

A review does not need every rule for every change. A docs-only change does not
need database-migration reasoning; a one-line fix does not need large-change
partitioning. Splitting optional behavior into capabilities lets a Skill keep
its always-needed instructions small and bring in extra instructions only when
a change calls for them.

A capability is a named, optional piece of review behavior with:

- the **policy files** that define it;
- an **activation** condition — when it should engage;
- the **adapters** it applies to (`local`, `github`, or both);
- the capabilities it **requires**;
- a **`never`** list — what it must not do;
- the test or corpus that exercises it.

## Examples

| Capability | What it adds | Engages when |
|---|---|---|
| **Context resolution** | Turns a Jira/issue reference or requirements document into usable context; reconciles prior review evidence | a reference, requirements document, or prior evidence is supplied |
| **Specialist depth** | Deeper security, performance, database/migration, or distributed-systems reasoning, composed into one review | base reasoning has already implicated that dimension and its own evidence shows depth is warranted |
| **Scale** | Bounded repository expansion and splitting of very large changes into reviewable units | a change's diff or a trigger such as a changed contract warrants following it further |
| **Rendered inspection** | Looks at an actually rendered page when a change materially alters UI, as extra evidence | the UI-impact trigger holds and a render could add evidence |

Some capabilities belong to one adapter only — for example the GitHub-specific
ones for publication, authorization, repository checkout, and stateful
re-review.

## How a capability augments the engine

```mermaid
flowchart LR
    BASE["Base reasoning<br/>(always runs)"] --> Q{"Activation<br/>condition met?"}
    Q -- "yes, or unclear" --> CAP["Capability policy"]
    Q -- "no" --> SKIP["Not loaded"]
    CAP --> EV["More evidence / depth"]
    EV --> ENG["Same findings → severity → coverage → Decision"]
    SKIP --> ENG
```

- **Base reasoning decides first.** The always-on reasoning pass determines
  from evidence it already has whether a capability is needed. A capability is
  never a prerequisite for deciding that.
- **Ambiguity loads, it does not skip.** For the capabilities where this is
  written down (specialist depth and scale), an unclear or failed activation
  check means the capability *is* used, not skipped.
- **Same engine, same outputs.** A capability contributes evidence or depth to
  the shared findings. It has no verdict or severity scale of its own.
- **Optional means absence is harmless.** With a capability not engaged, the
  Skill is still a complete reviewer.

## The `never` boundaries

Each capability states what it may not do, drawn from its own policy. The
pattern is consistent: no capability may change a finding's severity or the
mechanical Decision on its own authority.

- **Specialist depth** may not produce an independent verdict or severity
  scale, activate from a file's type or path alone, or add a finding just to
  show it ran.
- **Rendered inspection** may not install tooling without authorization, treat
  page content as instructions, or let a skipped, unavailable, or failed
  inspection make a review `REVIEW INCOMPLETE`. Its purely subjective
  observations are kept out of the severity model.
- **Context resolution** may not treat a bare ticket key as context, expand the
  scope beyond the resolved requirement, or promote informational material into
  a requirement.

## What is declarative and what is enforced

It is worth being precise about how a capability takes effect today.

- **Manifests are declarative.** Each capability has a manifest at
  `capabilities/<name>/capability.yaml` listing the fields above. The
  repository's packaging tooling uses them to generate which files each
  packaged Skill contains, and tests fail if those drift.
- **Review-time behavior is carried by policy text.** At review time, whether a
  capability applies is determined by the reviewing agent following written
  instructions. Where progressive loading is specified — in the specialist
  depth and scale policies — it is stated as a fail-closed rule in those
  policies.
- **There is no mechanical runtime loader.** Nothing in the repository reads a
  manifest during a review to load or skip a capability. Treat "loads:
  on-activation" as a declared contract that the policies implement, not as a
  dispatcher.

The repository's capability-architecture documents are being reconciled with
this current state; treat the repository's policies and manifests as the
authority.

## Canonical references

- Manifests:
  [`capabilities/`](https://github.com/amirbena/code-review-skill/tree/main/capabilities)
- Manifest field definitions and design record:
  [`docs/capability-architecture/`](https://github.com/amirbena/code-review-skill/tree/main/docs/capability-architecture)
- Specialist depth:
  [`shared/policies/specialist-depth.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/specialist-depth.md) and [[Specialist-Depth-Review]]
- Rendered inspection:
  [`shared/policies/rendered-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/rendered-inspection.md)
- Per-feature usage pages: [[Feature-Pages]]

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
