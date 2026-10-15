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

The system has three architecture areas, kept separate on purpose. Inside
the product area, the two Skills are adapters over one shared engine.
Distribution and benchmarking sit around the product: one delivers it, the
other checks it, and neither is consulted while a review runs.

```mermaid
flowchart TB
    subgraph PRODUCT["Product architecture — what runs when someone asks for a review"]
        L["local-code-review<br/>adapter"] --> E["Shared review engine"]
        G["github-pr-review<br/>adapter"] --> E
        E --> D["Findings → Decision → Output"]
        C["Capabilities (optional depth)"] -.-> E
    end
    subgraph BENCH["Benchmark architecture — checks that the review stays correct"]
        T["Deterministic tests"] --> B["LLM benchmark (scheduled)"]
    end
    subgraph DIST["Distribution architecture — how the Skills reach users"]
        P["Build → packaged Skills → distribution repository"]
    end
    BENCH -. "verifies" .-> PRODUCT
    PRODUCT -. "is packaged by" .-> DIST
```

## Product architecture

Skills, adapters, the shared review engine, optional capabilities, and the
execution flow from a Review Target to a Decision.

- [[Shared-Review-Engine]] — the common kernel: scope, reasoning, evidence,
  severity, coverage, and the decision rule. Start here.
- [[Local-Code-Review-Architecture]] and [[GitHub-PR-Review-Architecture]]
  — the two adapters: how each acquires its target and delivers its result.
- [[Capabilities]] — optional pieces of review behavior (resolving a
  ticket, going deeper on a security-sensitive change, rendering a UI) that
  load only when a review needs them and add evidence to the same engine.
  They do not become separate reviewers.
- Concept-level pipeline walkthrough: [[How-the-Review-Model-Works]].
  Using the Skills rather than building them: [[Choosing-a-Review-Skill]],
  [[Local-Code-Review-Guide]], [[GitHub-PR-Review-Guide]].
- Canonical, exhaustive map:
  [`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md).

## Distribution architecture

How the Skills are built, packaged, published, and installed.

- [[Packaging-and-Portability]] — source layout versus the packaged
  layout, the deterministic build, the generated distribution repository,
  and runtime portability.
- Install and update commands per tool, and which install paths are
  verified:
  [`docs/distribution.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/distribution.md).
- Release process:
  [`docs/RELEASE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/RELEASE.md).

## Benchmark architecture

How the repository checks that the Skills stay correct. This is a separate
system from the review itself: it checks the Skills and is never consulted
while a review runs.

- [[Reliability-and-Benchmarks]] — deterministic tests versus the LLM
  benchmark, and where each sits. Start here.
- [[Benchmark-Testing]] — the benchmark pipeline in detail: case selection,
  the scheduled lanes, drift detection, and publication.
- What a review records about itself (telemetry) is related but not the
  same thing as benchmark ground truth:
  [[Feature-Review-Execution-Telemetry]].

## Two boundaries worth knowing early

- **Orchestration is not the Skills' job.** Neither Skill decides when it
  runs again. `local-code-review` requires fresh, explicit approval for
  every invocation, including re-reviews after a fix. See
  [`policies/review-orchestration-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/policies/review-orchestration-policy.md).
- **Some things are deliberately not built.** For example, neither Skill
  automatically executes the code under review: checking out a PR never
  runs its tests, build, or hooks. Running a declared command or a
  reproduction as evidence happens only through the conditional
  [[Feature-Runtime-Validation-Evidence]] capability. The canonical list is the
  "Future work" section of
  [`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md);
  read it there so it does not go stale here.
