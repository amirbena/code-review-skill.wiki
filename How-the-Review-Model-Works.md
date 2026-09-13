# How the Review Model Works

A concept-level walkthrough of the review pipeline both Skills run. Full
detail: [`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md)
§2 "Core Pipeline."

## The shared standard, split delivery

```text
                     Shared Review Standard
             (shared/policies/ — scope, severity, evidence,
              review-context, review-evidence, ownership)
                              │
              ┌───────────────┴───────────────┐
              │                               │
      local-code-review                github-pr-review
              │                               │
   local Git delta                   GitHub PR delta
              │                               │
   one returned report                report, or GitHub
                                       publication (active)
```

Everything above the split is one copy consumed identically by both
Skills — P0/P1/P2 semantics never diverge. See
[[Repository-Documentation-Map]] for exactly which file owns which rule.

## Three phases, every review

1. **Resolve inputs** — turn the invocation into a normalized Review
   Target (never widened later), optional Review Context, Repository
   Context, and optional Existing Review Evidence.
2. **Reason** — read-only state inspection, compute the exact delta,
   optionally prepare a repository-backed checkout (`github-pr-review`
   only), plan sequential or parallel execution, produce candidate
   findings, then reconcile them centrally.
3. **Decide and deliver** — one aggregator applies the shared severity
   model to produce one P0/P1/P2 finding set and one decision, rendered
   as a local report or a GitHub review.

## Concepts you'll see repeatedly

- **Review Target** — the only thing whose defects a decision blocks:
  the local delta, or the PR delta. Never expanded by context.
- **Review Context** — optional evidence about intended scope
  (requirements, a ticket, an ADR, a plan). Shapes what's inspected, is
  never itself a verdict. See [[Review-Context-and-Existing-Evidence]].
- **Repository Context** — surrounding code, `AGENTS.md`/`CLAUDE.md`
  instructions, architecture docs, tests. Refines *how* code is judged.
- **Existing Review Evidence** — prior findings, resolved findings,
  settled decisions from an earlier review pass, reconciled against the
  *current* target — never blindly inherited.

## Always-on reasoning passes

Every review — regardless of size — runs a fixed set of deterministic
passes emitted as subordinate metadata, never as a merge gate on their
own:

- **Change-risk / review-depth classification** — a fixed signal catalog
  (auth, migration/schema, concurrency, public API, sensitive path,
  infra/config, diff size) maps to `standard` / `elevated` / `deep`.
- **Repository-expansion** — bounded, ring-based follow-through on fired
  triggers (call site, interface/contract, migration/schema, config
  consumer), scaled by that same depth.
- **Large-PR partitioning** — conditional; activates only above a fixed
  diff-size threshold, splitting a large change into coherent review
  units that are each fully reviewed and then aggregated/de-duplicated.
- **Review stopping criteria** — states whether coverage was complete;
  an incomplete review renders as an explicit incomplete outcome, never
  as clean.

Canonical detail for all four:
[`shared/policies/`](https://github.com/amirbena/code-review-skill/tree/main/shared/policies)
(`change-risk-signals.md`, `repository-expansion.md`,
`large-pr-partitioning.md`, `review-stopping-criteria.md`).

## Base reasoning, then evidence-driven depth

Every dimension "Semantic change-implication reasoning" identifies gets
base-level reasoning, unconditionally — no risk domain is opt-in. On top
of that, one further question is asked per materially implicated
dimension: does the evidence already gathered justify going deeper with
domain-specific reasoning?

```text
base semantic reasoning
    ↓
materially implicated concern
    ↓
evidence-driven specialist-depth decision
    ↓
0..N domain-specific deepening capabilities
    ↓
one unified review
```

That decision is evidence-driven — never a file-type, path, or framework
router — and zero, one, or several capabilities may engage on the same
review, composing into one review rather than separate verdicts. Full
walkthrough, the implemented capabilities, and the benchmark that pins
this contract: [[Specialist-Depth-Review]].

## From findings to a decision

Once findings are finalized, the decision is derived **mechanically**,
never as separate judgment — see [[Severity-and-Decision-Model]].

## Where this doesn't cover you

This page is explanatory. For the exact pipeline diagram, stage-by-stage
ownership, and the optional-capability list (parallel review, runtime
validation, stateful delta re-review, stacked-PR review), read
[`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md)
directly — this page never overrides it.
