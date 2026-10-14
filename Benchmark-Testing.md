# Benchmark Testing

A contributor-oriented orientation page for **this repository's own**
review-quality benchmark and its new PR-time selection/gating pipeline —
not a user-facing capability of either Skill. Every rule here is owned by
[`docs/benchmark-measurement-architecture/benchmark-measurement-architecture-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/benchmark-measurement-architecture/benchmark-measurement-architecture-model.md)
and [`benchmark/`](https://github.com/amirbena/code-review-skill/tree/main/benchmark) (ownership: [`benchmark/README.md`](https://github.com/amirbena/code-review-skill/blob/main/benchmark/README.md)) —
this page links out rather than restating them, per the same
canonical/Wiki boundary [[Feature-Pages]] states for feature pages.

## Why it exists

Three things used to be true independently: a fixed benchmark corpus
existed ([`benchmark/corpus/`](https://github.com/amirbena/code-review-skill/tree/main/benchmark/corpus)),
deterministic match/quality metrics existed
([`match-criteria.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/match-criteria.md),
[`missed-and-incorrect-findings.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/missed-and-incorrect-findings.md),
[`severity-accuracy.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/severity-accuracy.md),
[`duplicate-noise.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/duplicate-noise.md)),
but nothing decided *which* corpus cases a given PR should actually run
against, or *where* real behavioral execution runs at all. The new
pipeline (epic
[#329](https://github.com/amirbena/code-review-skill/issues/329)) closes
that gap: a bounded, deterministic, explainable PR-time selection signal,
plus two maintainer-controlled scheduled Cloud Routine lanes — a
**sentinel** loop (the 4 permanent canonical cases, every 3 days) and a
**comprehensive** loop (every `benchmark-case/v2` fixture in the corpus
tree, weekly) — each with its own independently-keyed baseline
([#431](https://github.com/amirbena/code-review-skill/issues/431)),
replacing the retired ad hoc PR-level classifier check.

## What it does

- **Classifies** each PR diff and each corpus case into one small, closed,
  alias-free taxonomy, then narrows candidates through a precomputed
  inverted index — [`taxonomy.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/taxonomy.md)
  ([#333](https://github.com/amirbena/code-review-skill/issues/333)).
- **Selects a bounded Top-K** of the narrowed candidates by a deterministic,
  weighted Case Relevance Score, requiring a **60% Selection Coverage**
  threshold and surfacing an explicit, non-silent `insufficient-coverage`
  outcome instead of a silent green check —
  [`selection.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/selection.md)
  ([#334](https://github.com/amirbena/code-review-skill/issues/334)).
- **Shadow-validates** the selector against broader nightly evidence
  (case-level miss rate, redundancy rate) before anyone trusts it —
  [`shadow-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/shadow-validation.md)
  ([#335](https://github.com/amirbena/code-review-skill/issues/335)).
- **Runs two scheduled lanes** on maintainer-controlled Claude Cloud
  Routines — sentinel (the 4 fixed canonical cases, every 3 days) and
  comprehensive (every `benchmark-case/v2` fixture in the corpus tree,
  derived programmatically, weekly) — each independently baselined, and
  manages drift per lane as a deduplicated GitHub issue lifecycle —
  [`nightly-history-and-baseline.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/nightly-history-and-baseline.md),
  [`drift-detection-and-regression-lifecycle.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/drift-detection-and-regression-lifecycle.md)
  ([#338](https://github.com/amirbena/code-review-skill/issues/338),
  [#339](https://github.com/amirbena/code-review-skill/issues/339),
  [#431](https://github.com/amirbena/code-review-skill/issues/431)).
- **Retired** the original, less-precise `benchmark_ci_classifier.py`
  PR-level GitHub Actions check as a redundant third path
  ([#420](https://github.com/amirbena/code-review-skill/issues/420)) —
  there is no independent Actions benchmark execution path left.

## When it applies

Informational, not a merge gate. This is deliberate and load-bearing, not
an interim state: the pipeline runs on every applicable PR, and on two
independent Cloud Routine schedules (sentinel every 3 days, comprehensive
weekly, both targeting a 01:00 Israel-local start / 04:00 max-completion
window that the Cloud Routine's own scheduling configuration owns — never
repository runtime logic), but never blocks a normal contributor PR or
merge.
Real behavioral execution only ever happens through a maintainer-
controlled runtime (Claude Cloud Routines) — never automatically from
contributor PR automation. A future required, fail-closed gate would need
a separately-decided, currently-not-pursued automatic/repository-triggered
runtime class; it is not this architecture's current direction. Full
rule: [`runtime-execution-contract.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/runtime-execution-contract.md)
§2.2/§4.3.

## How it fits together

```text
PR diff
  → classify into canonical taxonomy        (#333)
  → look up candidates via inverted index   (#333)
  → deterministic bounded Top-K selection   (#334)
  → require >= 60% weighted coverage        (#334)
  → (optional, maintainer-controlled) real execution against a
    qualifying Class 2 runtime — never a contributor/merge prerequisite
```

The scheduled branch (`#338`/`#431` → `#339`) — its sentinel and
comprehensive lanes running independently, each with its own baseline —
runs in parallel and only rejoins this chain at `#335`'s
shadow-validation, which needs both the PR-time selector's output and
the scheduled branch's classified regression history as its evidence
source. The full nine-issue dependency order, the layer
ownership table, and the two-execution-class runtime contract (Class
1 automatic/untrusted — currently unprovisioned and not pursued further;
Class 2 maintainer-controlled — the only one in active use) are canonical
in
[`benchmark-measurement-architecture-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/benchmark-measurement-architecture/benchmark-measurement-architecture-model.md).

## Three kinds of signal — keep them apart

- **Review-time evidence** supports a finding while a review runs.
- **Observational telemetry** records what a review inspected and never
  affects it — see [[Feature-Review-Execution-Telemetry]].
- **Benchmark ground truth** (this page) asks whether the reviewer was
  *right* against fixed, versioned cases with known-correct findings. It
  runs against the corpus, never against a real user's PR.

Telemetry is not ground truth: neither substitutes for the other. Historical
analytics and repository-scoped learning are a product-layer boundary
outside the Skill, recorded in the
[architecture model](https://github.com/amirbena/code-review-skill/blob/main/docs/benchmark-measurement-architecture/benchmark-measurement-architecture-model.md)
("Product-layer boundary decision").

## Reliability-boundary checks

Three benchmark-side additions test whether review output can be trusted.
They are benchmark evidence only — none of them changes a live review:

- **Citation-existence check**
  ([#349](https://github.com/amirbena/code-review-skill/issues/349)): mechanically
  checks that the file, line span, symbol and quoted evidence a finding
  cites exist in the reviewed tree; each finding is `verified`,
  `fabricated` or `unverifiable`. It proves existence, not that the code
  was inspected —
  [`citation-fidelity.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/citation-fidelity.md).
- **Blocking-verdict proof**
  ([#350](https://github.com/amirbena/code-review-skill/issues/350)): a
  corpus fixture with an unambiguous blocking defect, asserting the real
  Skill never renders a clean verdict for it.
- **Verdict-consistency research**
  ([#351](https://github.com/amirbena/code-review-skill/issues/351)):
  a research record only; it recommends a narrow pre-publication check but
  implements nothing —
  [`verdict-consistency-boundary-research.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/benchmark-measurement-architecture/verdict-consistency-boundary-research.md).

The citation-grounding model
([#348](https://github.com/amirbena/code-review-skill/issues/348)) is still
open, so grounding is **not** implemented and this page does not treat it as
such.

## Scheduled operations

How the scheduled lanes are provisioned, published and watched is covered
by a dedicated page tracked in
[#478](https://github.com/amirbena/code-review-skill/issues/478); this page
stays at the orientation level. Canonical detail:
[`runtime_platform/benchmark/scheduled-operations/`](https://github.com/amirbena/code-review-skill/tree/main/runtime_platform/benchmark/scheduled-operations).

## Where the code lives

| Concern | Script |
|---|---|
| Taxonomy classification + inverted index build | [`runtime_platform/benchmark/scripts/classify_pr_diff.py`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/scripts/classify_pr_diff.py), [`runtime_platform/benchmark/scripts/build_benchmark_index.py`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/scripts/build_benchmark_index.py) |
| Top-K selection | [`runtime_platform/benchmark/scripts/select_benchmark_cases.py`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/scripts/select_benchmark_cases.py) |
| Shadow-validation | [`runtime_platform/benchmark/scripts/shadow_validate.py`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/scripts/shadow_validate.py) |
| Nightly history + drift lifecycle | [`runtime_platform/benchmark/scripts/benchmark_history.py`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/scripts/benchmark_history.py), [`runtime_platform/benchmark/scripts/benchmark_drift.py`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/scripts/benchmark_drift.py) |
| Cloud Routine entrypoint | [`runtime_platform/benchmark/scripts/run_benchmark_routine.py`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/scripts/run_benchmark_routine.py) |

## Related pages

- [[Feature-Review-Execution-Telemetry]] — the observational record that sits
  beside, and is distinct from, this benchmark tree.
- [[Development-Workflow]] — general repository-development entrypoint.
- [[Repository-Documentation-Map]] — where every kind of canonical
  content lives, including `benchmark/`.
- [[Architecture-Overview]] — the Skills' own review architecture, a
  separate concern from this repository-development measurement tree.

## Canonical references

- [`docs/benchmark-measurement-architecture/benchmark-measurement-architecture-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/benchmark-measurement-architecture/benchmark-measurement-architecture-model.md) — the cross-component DAG, layer ownership, and runtime contract.
- [`benchmark/README.md`](https://github.com/amirbena/code-review-skill/blob/main/benchmark/README.md) — the full benchmark document map.

**Where this fits among the repository's checks:** [[Reliability-and-Benchmarks]].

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
