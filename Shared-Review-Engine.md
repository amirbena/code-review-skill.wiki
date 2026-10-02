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

## See also

- [[Architecture-Overview]]
- [[Local-Code-Review-Architecture]]
- [[GitHub-PR-Review-Architecture]]
- [[Capabilities]]
- [[How-the-Review-Model-Works]]
