# Reliability and Benchmarks

This page explains how the repository checks that the Skills stay correct —
and why that is a separate system from the review itself. Back to
[[Architecture-Overview]]. For contributor-level benchmark operation, see
[[Benchmark-Testing]].

## The central distinction

> **Deterministic tests validate contracts and small mechanisms. The
> benchmark is the LLM end-to-end regression layer.**

A review is performed by a language model following written policies. That
gives two different questions, answered by two different kinds of check:

- *Are the policies and mechanisms intact?* A deterministic test can answer
  this, the same way every time.
- *Does the model, following those policies, still find the right defects?*
  Only running a model against known cases can answer this, and the result
  can vary run to run.

## The layers

```mermaid
flowchart TB
    subgraph LLM["LLM regression — scheduled, not on any request path"]
        L3["Sentinel and Comprehensive benchmark runs"] --> L4["Drift detection → sealed evidence"]
    end
    subgraph DET["Deterministic — runs on every pull request"]
        D3["Benchmark fixtures + scoring rules"]
        D2["Reference models (executable contracts)"]
        D1["Policy and governance tests"]
        D0["Unit and integration tests"]
    end
    D0 --> D1 --> D2 --> D3 --> L3
```

From the bottom up:

| Layer | What it checks | Needs an LLM? |
|---|---|---|
| **Unit and integration tests** | The Python tooling: packaging, release, sandbox, scoring code | No |
| **Policy and governance tests** | That policy and runbook text is wired correctly — required wording, links, ordering, size limits | No |
| **Deterministic reference models** | Small test-only implementations of a contract (for example, the mechanical severity-to-decision rule), so the contract can be checked without a model | No |
| **Benchmark fixtures and scoring** | A fixed corpus of cases with expected findings, plus deterministic rules for matching a produced finding to an expected one and counting misses, false positives, severity errors, and duplicates | The scoring is deterministic; the review being scored is produced by a model |
| **LLM benchmark** | Runs the real reviewer over corpus cases and scores the output | **Yes** |
| **Sentinel / Comprehensive** | The two scheduled lanes: Sentinel runs a small fixed set of canonical cases frequently; Comprehensive runs the whole corpus less often | **Yes** |
| **Drift and sealed evidence** | Separates real regressions from run-to-run noise, confirms them, and stores each run as a sealed, content-hashed record that a publisher turns into tracking issues | Operates on the model runs' results |

## Where the benchmark sits

The benchmark is **outside the normal review request path** and **outside
normal pull-request CI**:

- No review consults it while running. A review does not read benchmark
  results.
- Pull-request validation runs the deterministic layers. It does not execute
  the LLM benchmark.
- The LLM lanes run on a maintainer-controlled schedule, in an environment
  outside GitHub Actions, and report through a separate publication step. Only
  the pull-request-time relevance step — choosing which corpus cases a change
  would touch — is a deterministic, explainable selection.
- The benchmark is a quality-observability signal for the maintainer, not a
  merge prerequisite for contributors.

```mermaid
flowchart LR
    subgraph REQ["Review request path"]
        R1["Adapter"] --> R2["Shared engine"] --> R3["Decision"]
    end
    subgraph CI["Pull-request CI"]
        C1["Deterministic tests"]
    end
    subgraph SCHED["Scheduled, maintainer-controlled"]
        S1["LLM benchmark"] --> S2["Drift"] --> S3["Sealed record → publisher"]
    end
    C1 -. "checks" .-> REQ
    S1 -. "samples" .-> REQ
```

## Related, but not the same: telemetry

A review can record what it inspected (files, expansions, stage completion).
That record is observational and never affects the Decision, and it is not
benchmark ground truth. See [[Feature-Review-Execution-Telemetry]].

## Canonical references

- Tests: [`tests/`](https://github.com/amirbena/code-review-skill/tree/main/tests)
  (see its README for the unit, policy, reference, and integration split)
- Benchmark corpus and ownership:
  [`benchmark/`](https://github.com/amirbena/code-review-skill/tree/main/benchmark)
- Benchmark contracts, scoring, schedule, drift, and sealing:
  [`runtime_platform/benchmark/`](https://github.com/amirbena/code-review-skill/tree/main/runtime_platform/benchmark)
- Cross-component design:
  [`docs/benchmark-measurement-architecture/`](https://github.com/amirbena/code-review-skill/tree/main/docs/benchmark-measurement-architecture)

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
