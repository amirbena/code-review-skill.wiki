# Architecture Overview

This page is the entry point to the architecture. It answers, briefly:
what `code-review-skill` is, what its major pieces are, why there are two
Skills, and what they share. The pages it links to go one level deeper.

This Wiki is explanatory. The repository is normative — when a page here
and a repository policy disagree, the policy wins. The exhaustive,
canonical map is
[`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md).

## What is `code-review-skill`?

A pair of **Code Review Agent Skills** that review code and return
evidence-backed **P0 / P1 / P2** findings and a single decision. A Skill
here is a bundle of written instructions that an AI agent follows, not a
running service. The review is performed by the agent reading those
instructions; the repository's Python code supports testing, packaging,
and benchmarking, and is not part of the review itself.

## Why two Skills?

The *target* being reviewed differs; the *standard* it is reviewed against
does not.

| Skill | Reviews | Delivers |
|---|---|---|
| `local-code-review` | the changes in a local Git repository (committed, staged, unstaged, untracked) | one report returned to the caller |
| `github-pr-review` | an existing GitHub Pull Request | a report, or — only when authorized — a GitHub review |

Each Skill is an **adapter**: it knows how to acquire its kind of target
and how to deliver the result. Everything in between is shared.

## What is shared?

One **shared review engine** — scope, reasoning, evidence rules, severity,
coverage, and the decision rule — consumed identically by both Skills, so
a P1 means the same thing in either. See [[Shared-Review-Engine]].

## The big picture

The system has three planes, kept separate on purpose. Inside the review
plane, the two Skills are adapters over one shared engine.

```mermaid
flowchart TB
    subgraph REVIEW["Review plane — what runs when someone asks for a review"]
        L["local-code-review<br/>adapter"] --> E["Shared review engine"]
        G["github-pr-review<br/>adapter"] --> E
        E --> D["Findings → Decision → Output"]
        C["Capabilities (optional depth)"] -.-> E
    end
    subgraph RELIABILITY["Reliability plane — checks that the review stays correct"]
        T["Deterministic tests"] --> B["LLM benchmark (scheduled)"]
    end
    subgraph DIST["Distribution plane — how the Skills reach users"]
        P["Build → packaged Skills → distribution repository"]
    end
    RELIABILITY -. "verifies" .-> REVIEW
    REVIEW -. "is packaged by" .-> DIST
```

| Plane | Purpose | Page |
|---|---|---|
| **Review** | Produce a review of one target | [[Local-Code-Review-Architecture]], [[GitHub-PR-Review-Architecture]], [[Shared-Review-Engine]], [[Capabilities]] |
| **Reliability** | Verify the policies and the review quality; never part of a review request | [[Reliability-and-Benchmarks]] |
| **Distribution** | Build and publish self-contained Skill archives | [[Packaging-and-Portability]] |

## Where capabilities and reliability fit

- **Capabilities** are optional pieces of review behavior — resolving a
  ticket, going deeper on a security-sensitive change, rendering a UI —
  that load only when a review needs them and add evidence to the same
  engine. They do not become separate reviewers. See [[Capabilities]].
- **Reliability infrastructure** — tests and a benchmark — sits outside
  the review path. It checks the Skills; it is never consulted while a
  review runs. See [[Reliability-and-Benchmarks]].

## Reading path

1. [[Shared-Review-Engine]] — the common kernel.
2. [[Local-Code-Review-Architecture]] — adapter one.
3. [[GitHub-PR-Review-Architecture]] — adapter two.
4. [[Capabilities]] — optional depth layered on the engine.
5. [[Reliability-and-Benchmarks]] — how the system is checked.

For how to *use* the Skills rather than how they are built, see
[[Choosing-a-Review-Skill]], [[Local-Code-Review-Guide]], and
[[GitHub-PR-Review-Guide]]. For the concept-level pipeline walkthrough, see
[[How-the-Review-Model-Works]].

## Two boundaries worth knowing early

- **Orchestration is not the Skills' job.** Neither Skill decides when it
  runs again. `local-code-review` requires fresh, explicit approval for
  every invocation, including re-reviews after a fix. See
  [`policies/review-orchestration-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/policies/review-orchestration-policy.md).
- **Some things are deliberately not built.** For example, neither Skill
  runs a target repository's own tests or build. The canonical list is the
  "Future work" section of
  [`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md);
  read it there so it does not go stale here.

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
