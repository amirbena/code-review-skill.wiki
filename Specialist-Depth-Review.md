# Specialist-Depth Review

How a review decides to go deeper than its base pass, and how the result
of going deeper stays one unified review. Canonical:
[`shared/policies/specialist-depth.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/specialist-depth.md),
routed to from
[`shared/policies/review-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-scope.md),
"Domain-specific deepening pass." This page is explanatory only — the
linked policies are the contract.

## The shape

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

**Base semantic reasoning** ([`review-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-scope.md),
"Semantic change-implication reasoning") runs unconditionally on every
review, for every dimension — no risk domain is opt-in. Some materially
implicated concerns are fully resolved right there. Others — an online
schema migration's backfill risk, a query's cardinality under real data
volume, a distributed failure-mode interaction — genuinely need deeper,
domain-specific reasoning to get right. Deciding *when* that deeper pass
is warranted, and how 0, 1, or several of them combine, is what this
capability owns. It never decides whether a dimension is considered at
all; that stays base reasoning's unconditional job.

## Activation is evidence-driven, never a router

File type, path, framework, language, and dependency name are signals
only — none is independently sufficient to require or suppress deepening.
A `*.sql` file does not by itself mean "run database specialist depth";
conversely, a persisted-state implication can arise from application code
that touches no `.sql` file at all (a changed cache-entry shape, a
changed queue-message schema). The trigger is what base reasoning's own
evidence shows, not what kind of file changed. See
[`specialist-depth.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/specialist-depth.md),
"Activation: evidence-driven, never routed," for the worked contrasts.

Loading is **fail-closed**: the activation predicate is decidable from
material base reasoning already produces, and if evaluating it is unclear,
incomplete, or fails, the specialist-depth policies load anyway. Ambiguity
resolves to load, never to skip. Not loading never narrows base reasoning;
it only changes when the deepening policies are consulted
(`specialist-depth.md`, "Conditional loading: fail-closed").

## Composition: 0..N capabilities, one review

A review may require zero, one, or several deepening capabilities. When
several materially implicated dimensions each warrant deepening, they
compose into **one** review — never independent reviewer verdicts,
severity scales, or output schemas. A capability-contributed finding is
an ordinary finding: same fields, same severity derivation, same
evidence bar. The only thing it additionally carries is an optional
`capability` provenance label (for example `security-deepening`) on the
shared finding contract — a provenance annotation, exactly like
`contextual evidence` and `runtime validation`, that never calculates,
raises, lowers, or overrides severity, identity, or the decision. A
capability that finds nothing beyond what base reasoning already
established contributes no finding merely to prove it ran.

Cascading activation — one deepening pass surfacing evidence that
implicates a further dimension — reuses the existing
[repository-expansion](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/repository-expansion.md)
ring/ceiling procedure and
[stopping criteria](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-stopping-criteria.md)
exactly as the base review does elsewhere. It is not a second expansion
mechanism, and not recursive "specialist calls specialist" machinery.

## Depth never expands remediation scope

Deeper reasoning may strengthen evidence, surface additional findings, or
justify a different severity — but going deeper never, by itself, widens
what the current change is required to fix. Whether remediation is
required at all, and how much belongs inside this change versus
follow-up work, stays governed exclusively by
[`remediation-scope-boundary.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/remediation-scope-boundary.md).
A capability may still legitimately conclude that broader remediation is
required — but that conclusion has to come from the finding's own
evidence, never from how sophisticated the analysis behind it was.

## Explicit user focus is additive only

Asking for deeper focus in a named domain ("focus especially on database
migration safety") may raise depth there immediately. It can never
narrow the base review's per-dimension obligation, suppress other
materially implicated dimensions, lower the evidence bar, or change
severity/remediation semantics. See [[Review-Context-and-Existing-Evidence]]
for how this fits alongside review context generally.

## Terminology

Use **specialist depth**, **specialist-depth capability**,
**domain-specific deepening**, or **adaptive deepening**. Avoid
"selectable review profile," "selected profile," or "reviewer persona" —
there is no user-facing selector, no persistent activation state, and no
independent per-capability verdict. ("Profile" still appears literally in
a few existing paths; that is not the same claim.)

## The implemented capabilities

Seven domain-specific deepening capabilities are implemented, each a
concrete depth owner for one dimension
[`review-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-scope.md)
already requires base reasoning to consider unconditionally. Six have their
own policy file under `shared/policies/`; dependency / supply chain is owned
by a section of `review-scope.md`:

| Capability | Deepens | Canonical policy |
|---|---|---|
| Security | Security / trust-boundary concerns base reasoning identified | [`security-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/security-deepening.md) |
| Distributed Systems | Concurrency / distributed-system semantics | [`distributed-systems-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/distributed-systems-deepening.md) |
| Database / Migration | Data / persistence, schema-evolution and migration risk | [`database-migration-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/database-migration-deepening.md) |
| Performance | Performance / scale concerns | [`performance-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/performance-deepening.md) |
| Deployment / Infrastructure | Infrastructure / deployment concerns in Kubernetes, Helm, Argo CD, Docker, Terraform, Jenkins, and GitHub Actions configuration (other technologies receive base reasoning only) | [`deployment-infrastructure-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/deployment-infrastructure-deepening.md); see [[Feature-Deployment-and-Infrastructure-Review]] |
| Engineering Design | Design content (HLD, ADR, RFC, design doc) that the reviewed change adds or modifies, once base reasoning finds the proposed behavior implicates a dimension; distinguishes a proposal from an accepted decision. It is not a design-approval workflow | [`engineering-design-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/engineering-design-deepening.md); see [[Feature-Engineering-Design-Review]] |
| Dependency / Supply Chain | Infrastructure / deployment: manifest, lockfile, base-image, and CI-action changes. An opt-in dependency-tree inspection supplements it | [`review-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-scope.md#dependency--supply-chain-deepening-review), "Dependency / supply-chain deepening review"; [`dependency-tree-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/dependency-tree-inspection.md); see [[Feature-Dependency-Tree-Inspection]] |

Each follows the identical shape: it never decides whether its dimension
is considered at all (base reasoning always does that); it only decides
whether the evidence already gathered justifies tracing further than the
base pass affords. None is a generic linter, a CVE/SAST scanner, or a
vulnerability feed; each states explicitly what it does not replace in
its own policy file. The `specialist-depth` capability manifest
([`capabilities/specialist-depth/capability.yaml`](https://github.com/amirbena/code-review-skill/blob/main/capabilities/specialist-depth/capability.yaml))
lists the composing policy files and the benchmark corpora that exercise
them. This table is a snapshot; the manifest and `review-scope.md` are the
authority (see [[Repository-Documentation-Map]]).

## Benchmark coverage

A dedicated benchmark sub-corpus —
[`benchmark/corpus/specialist-depth-composition/`](https://github.com/amirbena/code-review-skill/tree/main/benchmark/corpus/specialist-depth-composition) —
pins the *architecture-level* composition contract this page describes,
as distinct from any single capability's domain correctness (which each
capability's own fixture corpus, e.g.
[`security-deepening/`](https://github.com/amirbena/code-review-skill/tree/main/benchmark/corpus/security-deepening),
already owns). It covers: zero/one/multiple capabilities composing into
one review, a superficial file/path signal that must not force
activation, semantic evidence triggering deepening with no expected file
type, cascading activation bounded by repository-expansion, and depth
never by itself expanding required remediation. It does not re-test any
capability's own domain reasoning — that would duplicate, not extend,
the domain corpora. See
[`benchmark/corpus/specialist-depth-composition/README.md`](https://github.com/amirbena/code-review-skill/blob/main/benchmark/corpus/specialist-depth-composition/README.md)
for the full case table; this Wiki does not reproduce it.

## What this is not

Per [`specialist-depth.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/specialist-depth.md),
"What this is not": a reasoning/composition contract, not a runtime
plugin engine. It does not add a generic plugin registry, a deterministic
file/path → specialist router, an external orchestration service, a new
agent per domain, persistent activation state, or a user-facing
specialist selector. The host reviewer performs the deeper reasoning
itself, under this contract.

**Capabilities in general:** [[Capabilities]].
