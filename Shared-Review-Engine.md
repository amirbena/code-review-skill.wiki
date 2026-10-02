# Shared Review Engine

This page explains the common kernel that both Skills use, so you can see
what is identical across them and how a review turns inputs into a
decision. Start at [[Architecture-Overview]] if you have not yet.

The engine is not a program. It is a set of shared policies and templates
that the reviewing agent follows. Details live in
[`shared/policies/`](https://github.com/amirbena/code-review-skill/tree/main/shared/policies)
and
[`shared/templates/`](https://github.com/amirbena/code-review-skill/tree/main/shared/templates);
this page does not list them.

## The causal spine

Every review, in either Skill, follows one chain of cause and effect:

```mermaid
flowchart LR
    T["Review Target"] --> F["Findings"] --> S["Severity"] --> C["Coverage"] --> D["Decision"] --> R["Rendering"]
```

- The **Review Target** fixes what can be reviewed. Nothing later widens it.
- **Findings** are defects supported by evidence.
- **Severity** classifies each finding as P0, P1, or P2.
- **Coverage** says whether the review actually finished its required work.
- The **Decision** is derived mechanically from severity and coverage.
- **Rendering** presents the result. It changes nothing upstream.

## The pieces

| Piece | What it is |
|---|---|
| **Review Target** | The change under review: the local changes, or the PR's changes. Never expanded by context. |
| **Review Context** | Optional statements of intent — requirements, a ticket, a design note. It focuses attention; it is not a verdict and never overrides what the code actually does. |
| **Repository Context** | Surrounding code, repository instructions (`AGENTS.md`), tests, config. It refines how the change is judged. |
| **Existing Review Evidence** | Optional prior findings and decisions. It is reconciled against the *current* target, never inherited as-is. |
| **Reasoning and depth** | One base reasoning pass runs for every review. The change's risk signals set a depth level, which bounds how far the review follows the change into the surrounding code. Large changes are split into coherent units and merged back. |
| **Findings** | Reconciled and de-duplicated into one set before severity is applied. |
| **Severity** | P0 and P1 block; P2 never blocks. |
| **Coverage** | `complete` or `incomplete`. An incomplete review is reported as `REVIEW INCOMPLETE`, never as clean. |
| **Decision** | `REVIEW CLEAN` / `CHANGES REQUIRED` (local) or `Approve` / `Request Changes` (GitHub), derived once. Only the label differs by adapter. |
| **Rendering** | A shared finding shape and summary shape, projected for each delivery surface. |

## What may enrich reasoning, and what may not decide

Several kinds of information can make a review better informed. None of
them independently owns the Decision.

| Information | May do | May not do |
|---|---|---|
| Review Context | Focus the review; support scope-boundary reasoning | Override implementation evidence; widen the target |
| Existing Review Evidence | Avoid repeating or contradicting settled points | Raise or lower a severity |
| Runtime validation (running a declared command or reproduction) | Add evidence to a finding | Rewrite a finding or the Decision |
| Finding confidence | Describe how well-supported a finding is | Lower the evidence bar, or change severity |
| Optional capabilities | Add evidence or depth | Change coverage or the Decision (see [[Capabilities]]) |
| Rendering options (shorter, "human" style, structured output) | Change presentation | Change findings, severity, or the Decision |

Only coverage is decision-affecting among these supporting fields, and
only in one direction: an incomplete review can never read as a clean one.

## Safeguards around the decision

- The decision is derived mechanically from severities; it is not a
  separate judgment that could contradict them.
- A **consistency check** compares the derived decision with the signal
  about to be shown, and withholds the result on a mismatch.
- Analysis and mutation are kept apart: neither Skill edits files, and
  GitHub writes are controlled by a separate authorization step (see
  [[GitHub-PR-Review-Architecture]]).

## Where adapters plug in

Adapters supply two things the engine does not: **how the target is
acquired** and **how the result is delivered**. See
[[Local-Code-Review-Architecture]] and [[GitHub-PR-Review-Architecture]].

Each adapter also has a few thin policies that *apply* the shared model to
its own situation (for example, how a local change or a PR becomes a
Review Target). Their stated role is placement, not new semantics.

## Canonical references

- Review reasoning and routing:
  [`shared/policies/review-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-scope.md)
- Severity and decision:
  [`shared/policies/severity.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/severity.md)
- Coverage:
  [`shared/policies/review-stopping-criteria.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-stopping-criteria.md)
- Context model:
  [`shared/policies/review-context.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-context.md)
- Finding and summary shapes:
  [`shared/templates/`](https://github.com/amirbena/code-review-skill/tree/main/shared/templates)

For user-level explanations, see [[How-the-Review-Model-Works]],
[[Severity-and-Decision-Model]], and
[[Review-Context-and-Existing-Evidence]].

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
