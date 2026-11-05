# Benchmark Testing

The benchmark measures review quality. It is a repository-development
tool: it is not packaged into any Skill and no Skill depends on it.
Contracts and harness: [`runtime_platform/benchmark/`](https://github.com/amirbena/code-review-skill/tree/release/v3/runtime_platform/benchmark);
corpus: [`benchmark/corpus/`](https://github.com/amirbena/code-review-skill/tree/release/v3/benchmark/corpus).

## What v3 measures

v3 is measured as a **Core floor** plus a **per-mini-skill uplift**:

- **Core floor.** A defect that is visible in the diff must be found by
  `review-core` alone. These cases run Core-only.
- **Uplift.** A case that genuinely needs domain expertise declares why,
  and runs with and without the mini-skill. The difference is that
  mini-skill's uplift, reported separately from the floor, along with its
  false-positive change and whether the decision stayed the same.
- **Clean guards.** Expected-clean cases: neither the Core nor a
  mini-skill may report a finding.
- **Selection and safety cases.** Selection cases check that a plain
  request stays Core-only, that `intent` selects only what the request
  justifies, and that `auto` never adds publication or execution. The
  sandbox-adversarial suite stays active. The v2 mutation-boundary,
  publication and trusted-host cases live in the frozen v2 epoch and are
  rebuilt for v3 from it
  ([retirement record](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/v3-architecture/v2-retirement.md)).

Every fixture (`benchmark-case/v3`) declares the skill set it runs with.

## A new baseline epoch

v3 records start a **new baseline epoch**. The v2 corpus is frozen
unchanged in `benchmark/corpus-v2/` as history; its sealed results stay
readable but are marked incomparable with v3. Cases that only measured
removed v2 mechanisms (policy loading, delegation, the Reviewer Brief,
risk depth and similar) were deleted.

## Scheduled execution is suspended

Scheduled benchmark runs are suspended until v3 is complete and are not
required for the release. A first Core-only run is recorded by a manual
run. When scheduled execution resumes after v3, the sentinel lane runs
Core-only.

## Three kinds of signal

Keep them apart: **deterministic tests** (does the tooling behave),
**benchmark scores** (does a review find known defects, with the noise
that implies), and **runtime telemetry** (what a particular run did).
Passing tests does not prove review quality, and a benchmark score does
not prove a particular review was correct.

## Working on it

Start from the benchmark README and the
[fixture format](https://github.com/amirbena/code-review-skill/blob/release/v3/runtime_platform/benchmark/fixture-format.md).
A change that touches review-quality measurement should run the benchmark
tests: see [[Development-Workflow]].
