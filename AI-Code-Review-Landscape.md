# AI Code Review Landscape

**Research snapshot: 2026-09-18.** This page is a neutral engineering
landscape analysis of AI code-review **engines** — how they reason about
and evaluate a code change — not a ranking, not a SaaS feature matrix,
and not marketing copy for `code-review-skill`. Products in this space
update monthly or faster; treat every claim below as time-stamped to this
snapshot and re-verify against the vendor's own current documentation
before relying on it. It is Wiki-only explanatory material and never
defines `code-review-skill`'s own behavior — the canonical source for
that is the repository itself (cited by file path throughout), with
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md)
as the permanent, narrative companion document.

## Review-engine summary

A 20–30-second scan of the review-engine dimensions detailed further down
the page (§1–§11 below; the evidence-discipline dimension, §3, is split
into two summary rows here — candidate-finding validation and evidence
grounding — matching its two detailed subsections, §3 and §6). Cells are
deliberately short and use a small, consistent vocabulary rather than a
checkmark, because the underlying evidence differs in kind, not just in
presence/absence — an **explicit contract** in this repository's own
policy files, a **documented** vendor mechanism, a **vendor
claim/benchmark** from marketing or a vendor-run study, and
**`Not publicly specified`** are four different evidence strengths, not
four ratings on one scale. Every cell links back to the full citation and
quote in its numbered section further down; this table is a summary of
that evidence, not a separate assessment. The scope, exclusions, labeling
conventions, and architectural framing behind this table are explained in
the sections immediately below it.

| # | Dimension | `code-review-skill` | Cursor Bugbot | GitHub Copilot code review | CodeRabbit | Qodo Merge | Greptile |
|---|---|---|---|---|---|---|---|
| 1 | Review-target correctness (§1) | Explicit contract — resolved review base, fail-closed, P0 on mismatch (#134, shipped) | Documented behavior — diffs against default base branch | `Not publicly specified` (base-resolution mechanics) | Documented — incremental per-push scoping; base-mismatch detection unspecified | Documented — per-commit trigger; base-mismatch detection unspecified | `Not publicly specified` |
| 2 | Context-aware reasoning (§2) | Explicit contract — bounded expansion (availability) + typed authoritative/informational evidence (reasoning quality), kept as two separate mechanisms | Documented mechanism — repo rule files + similar-code lookup | Documented mechanism — instruction files/memory; reasoning-quality claim is unverified marketing language | Documented mechanism — definition/reference map, commit-co-change mining | Documented mechanism — full-repo access, PR-history-derived rules | Documented mechanism — codebase graph (most explicit availability claim found) |
| 3 | Candidate finding validation (§3) | Explicit contract — 6-gate observation→claim→evidence→causal-chain→disconfirmation pipeline, plus a closed 5-value `confidence` field | `Not publicly specified` | Not documented as a mechanism; hallucination risk disclosed instead | Documented — judge-model grounding + generated verification checks ("receipts") | Documented — parallel specialist agents + judge-agent confidence filter | Per-finding confidence score surfaced to reader; pre-publication filtering unspecified |
| 4 | Evidence grounding (§6) | Explicit contract — findings attributable to code evidence, plus typed authoritative/informational provenance; informational sources cannot create findings | `Not publicly specified` | `Not publicly specified` | Vendor claim — reviews come with "receipts": reasoning plus linter/security-scanner/generated-check output | `Not publicly specified` | `Not publicly specified` |
| 5 | Causal / root-cause reasoning (§4) | Explicit contract — causal-center derivation, shared-root-cause bar, "fail open toward separate findings" on weak evidence | `Not publicly specified` | `Not publicly specified` | `Not publicly specified` | `Not publicly specified` | `Not publicly specified` |
| 6 | Finding consolidation / duplicate handling (§4) | Explicit contract — required, exhaustive "affected locations" list on any consolidated finding | `Not publicly specified` | `Not publicly specified` | `Not publicly specified` | Documented, semantics differ — judge-agent removes duplicates across its own parallel agents' output, not single-defect multi-site consolidation | `Not publicly specified` |
| 7 | Finding placement / locality (§5) | Explicit contract — fix/action location derived first; GitHub inline-commentability ranked last, never overrides it | Documented — comments at "exact location"; anchor-choice logic unspecified | `Not publicly specified` | Documented — comment "points at a specific span"; anchor-choice logic unspecified | Documented — file/line + fix suggestion; anchor-choice logic unspecified | Documented — inline comments at specific lines; anchor-choice logic unspecified |
| 8 | Severity semantics (§7) | Explicit contract — P0/P1/P2 with defined entry criteria and an explicit blocking rule, decoupled from wording/tone | `Not publicly specified` (no taxonomy found) | `Not publicly specified` | `Not publicly specified` (informal labels only) | Documented, semantics differ — 1–5 effort score + security flag, no published taxonomy definition | Documented — published P0/P1/P2 taxonomy with stated meanings (own definitions, coincidental label overlap) |
| 9 | Decision / verdict derivation (§8) | Explicit contract — deterministic P0/P1 tally, runs once, explicitly excludes wording/finding-count as inputs | Documented — merge-blocking is opt-in (default `neutral`) | Documented — comment-only by default, does not count toward required approvals | `Not publicly specified` | `Not publicly specified` | Documented — 0–5 aggregate PR score with defined meanings; whether it drives an actual merge gate is unspecified |
| 10 | Re-review / revision-state handling (§9) | Explicit contract — deterministic SHA-based staged-delta fingerprint + separate per-finding validation state | Verified — incremental, reviews only commits since previous review | Documented — re-review is opt-in; vendor discloses a known duplicate-comment risk | Verified — incremental per-push scoping (most explicit default among competitors) | Documented — per-commit trigger updates the same comment; SHA-identity tracking unspecified | `Not publicly specified` beyond a UI-level re-trigger |
| 11 | Uncertainty / fail-closed behavior (§10) | Explicit contract — a named fail-closed principle restated consistently across base-resolution, context-expansion, and runtime-validation policies | `Not publicly specified` | Not documented as a mitigation; hallucination risk disclosed instead | Documented filtering step (judge model drops ungrounded findings) — not stated as a named principle | Documented filtering step (judge agent drops low-confidence findings) — not stated as a named principle | Uncertainty surfaced via confidence score, not suppressed; further behavior `Not publicly specified` |
| 12 | Behavioral evaluation / regression measurement (§11) | Deterministic contract tests (CI-enforced, spec-consistency only) + a defined benchmark corpus/metric contract; no public aggregate accuracy number located | Vendor claim — "resolution rate" methodology (52%→70%+ internal), no false-positive rate published | Vendor claim — "industry-standard and internal" benchmarks referenced, no numbers disclosed | Vendor-promoted third-party benchmark ("Martian"): F1 51.2%, precision 49.2%, recall 53.5% | Vendor benchmark (own methodology, public artifacts): F1 60.1%, highest recall among tools compared | Vendor benchmark (own methodology): 82% catch rate on a 50-bug/5-repo set |

> **Interpretation note:** "Not publicly specified" means the reviewed
> public material does not establish an explicit engine behavior or
> contract; it does not mean the system lacks that behavior. Likewise, an
> explicit contract does not by itself demonstrate superior behavioral
> quality — see §11: no head-to-head accuracy comparison exists between
> `code-review-skill` and any competitor on this page.

Cursor Agent Review and Amazon Q Developer are intentionally left out of
this table — neither had reasoning-level public documentation sufficient
to research at this depth in this pass (see their own note near the end
of the page); a row of nearly all `Not publicly specified` cells would
not add scannable information.

## What this page compares, and what it deliberately excludes

The question this page asks is **"how does each engine reason about and
evaluate a code change?"** — not "which product has more features?" That
second question is a legitimate one, but it is a different question, and
answering it well would require comparing dimensions that say nothing
about review-reasoning quality: IDE UX, dashboards, organization
administration, pricing/tiers, hosted infrastructure, SaaS integrations
(Jira/Linear/Slack/etc.), installation/setup experience, enterprise
access controls, whether an engine can *edit or mutate* implementation
code, one-click autofix as a product feature, and general coding-agent
capability unrelated to review reasoning.

Those are **intentionally out of scope** below, for a specific reason:
none of them are evidence about whether a review's findings are correct,
well-grounded, correctly localized, or correctly weighted. A product can
be excellent on every one of those axes and still produce a review whose
findings are ungrounded; a product can be weak on all of them and still
reason carefully about a diff. Conflating the two produces a
feature-breadth ranking that answers the wrong question for this page's
purpose. Two specific conflations to watch for, since they're easy to
make by accident:

- **External context connectivity is not the same as reasoning quality
  over supplied context.** Whether an engine *can* read a Jira ticket is
  a connectivity question; how carefully it separates an authoritative
  requirement from an unresolved chat comment once it has that context is
  a reasoning question. This page is interested in the second question,
  addressed under "Context reasoning" below.
- **Autofix capability is not the same as review quality.** Whether an
  engine can *also* patch the code it flagged is a separate capability
  from whether the finding it produced was correct in the first place.

## `code-review-skill`'s architectural starting point

`code-review-skill` is not a standalone SaaS product with its own hosted
review engine. It is a pair of portable agent-skill definitions —
Markdown/YAML instructions and policy files, defined in
[`AGENTS.md`](https://github.com/amirbena/code-review-skill/blob/main/AGENTS.md)
and [`shared/policies/`](https://github.com/amirbena/code-review-skill/tree/main/shared/policies) —
that run *inside* an existing agent runtime (Claude Code, Codex, Cursor,
or any other Agent Skills-compatible host); the runtime and its
underlying model supply the actual reasoning capability. Every other
engine on this page is a standalone product operating its own hosted
review pipeline. That is a genuine category difference for the
*deployment* question, but it is orthogonal to the question this page
asks: a prompt-and-policy package and a hosted SaaS pipeline can both be
evaluated on whether their review reasoning is well-specified and
well-grounded, and that comparison is what follows.

The interesting question for this project specifically is not "does it
have more features than commercial products?" — it structurally cannot,
being a policy package rather than a platform. It is: **what explicit
guarantees and reasoning stages govern how a review is produced?** That
is a fair question to ask of any of these engines, whether or not the
answer is publicly documented.

## How to read the labels below

- **Verified capability** — confirmed against the vendor's own current
  documentation, fetched during this research pass (2026-09-18).
- **Vendor claim** — stated by the vendor but not independently verified
  by us beyond reading their own materials.
- **Independent evidence** — third-party coverage or benchmark; treated
  as lower-confidence than a primary vendor source and never used to
  assert an internal mechanism the vendor itself doesn't document.
- **Repository evidence** — for `code-review-skill`, a claim backed by a
  specific current file in this repository, cited by path.
- **Our interpretation** — a comparison or inference drawn here, not a
  direct quote from any source.
- **`Not publicly specified`** — used explicitly wherever no reliable
  public documentation could be found for a dimension, rather than
  inferring a mechanism from marketing language ("AI-powered," "deep
  understanding") or guessing at internal architecture. **The absence of
  public documentation is not evidence that a capability does not
  exist** — it means only that this page cannot make a claim about it.

None of the sections below use "winner," a score, a tier, or an overall
ranking. The goal is for a reader to understand architectural
differences in review reasoning, not to declare which engine is best.

## Engines covered

`code-review-skill`, CodeRabbit, Qodo Merge (PR-Agent), Greptile, GitHub
Copilot code review, and Cursor Bugbot are researched in detail below.
Cursor Agent Review (Cursor's local in-editor complement to Bugbot) and
Amazon Q Developer code review remain on the page for continuity with
prior snapshots, but neither had reasoning-level documentation
sufficient to research at this depth in this pass — see their notes at
the end of the comparison table and the discontinuation note for Amazon
Q.

## `code-review-skill`'s review pipeline

Where the repository defines an explicit reasoning stage, it looks
approximately like this — shown here as the organizing frame for the
dimension-by-dimension comparison that follows, not as a claim that any
other engine shares this structure:

```text
Review target / base resolution   (shared/policies/review-base-policy.md)
            ↓
Context reasoning                 (shared/policies/repository-expansion.md,
                                    docs/review-context/contextual-evidence-model.md)
            ↓
Candidate finding validation      (shared/policies/review-scope.md §"Candidate-finding
                                    validation", docs/candidate-finding-validation/)
            ↓
Root-cause consolidation          (shared/policies/root-cause-consolidation.md)
            ↓
Finding placement                 (shared/templates/finding.md,
                                    skills/github-pr-review/policies/finding-placement.md)
            ↓
Severity                          (shared/policies/severity.md)
            ↓
Deterministic decision            (shared/policies/severity.md
                                    "Decision derivation (mechanical)")
            ↓
Output / publication consistency  (shared/templates/finding.md,
                                    skills/*/policies/review-output.md)
```

This is a conceptual model verified against the current repository, not
a literal execution trace — each stage is a distinct owning policy file,
and the same finding set flows through all of them before a decision is
rendered.

## Dimension-by-dimension comparison

### 1. Review-target correctness

*What exactly is being reviewed, and does the engine validate that it's
reviewing the intended change?*

**`code-review-skill`** — **Repository evidence.** Issue
[#134](https://github.com/amirbena/code-review-skill/issues/134) landed
(commits
[`fe6a616`](https://github.com/amirbena/code-review-skill/commit/fe6a616)
and
[`aa0d477`](https://github.com/amirbena/code-review-skill/commit/aa0d477))
as
[`shared/policies/review-base-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-base-policy.md).
It defines a **repository-resolved review base** — resolved from (1) an
explicit statement in the target repository's own `AGENTS.md`/`CLAUDE.md`
or contribution guide, or, absent that, (2) the repository's actual
configured default/target branch — and treats a change targeting the
wrong base as one blocking P0 finding, reported before implementation
findings. The policy's own wording: **"Git `HEAD` is never substituted as
the repository-resolved review base merely because it is `HEAD`."** When
the base can't be reliably resolved, the policy is explicit that it
**fails closed**: "this policy emits nothing — no finding, no invented
branch name... Reporting a violation the evidence does not actually
support is worse than reporting nothing." Per-skill: `github-pr-review`
uses the PR's own declared base ref; `local-code-review` resolves the
base the same way `repository-state.md` already does for its own state
categories.

**Cursor Bugbot** — Vendor claim: `/review-bugbot` "reviews your branch
changes... including committed and uncommitted changes" and "compares
against your default base branch"; incremental automatic reviews cover
"commits since the previous review." Force-push handling and explicit
wrong-base detection: `Not publicly specified`.

**GitHub Copilot code review** — `Not publicly specified` for base-branch
resolution mechanics. Documented: re-review after a push is **opt-in**,
not automatic by default.

**CodeRabbit** — Vendor-documented incremental-review default
(`auto_incremental_review: true`): "re-reviews a PR after each new push,
focusing on the commits added since the last review." Force-push-specific
and wrong-base-detection behavior: `Not publicly specified`.

**Qodo Merge** — A "Per commit" trigger is documented ("Qodo updates the
same review comment as new commits land"). Base-branch resolution and
force-push handling: `Not publicly specified`.

**Greptile** — Re-review on new commits is shown in the product UI (a
review counter, manual re-trigger); the underlying base-resolution
mechanism is `Not publicly specified`.

### 2. Context reasoning

*What context is available, and — the harder question — how is
reasoning quality distinguished from mere context availability once that
context is present?*

**`code-review-skill`** — **Repository evidence**, two separate
mechanisms answering the two separate questions:
[`shared/policies/repository-expansion.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/repository-expansion.md)
governs *availability* — a fixed catalog of four expansion triggers
(call-site, interface/contract, migration/schema, config-consumer), each
followed through a bounded, ring-based investigation whose ceiling scales
with `change-risk-signals.md`'s `standard`/`elevated`/`deep`
classification, explicitly "a ceiling, not a target": "Stop at the first
ring that establishes or disproves the question the trigger raised."
[`docs/review-context/contextual-evidence-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/review-context/contextual-evidence-model.md)
(design record for
[#118](https://github.com/amirbena/code-review-skill/issues/118),
referenced but not restated by the packaged
[`shared/policies/review-context.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-context.md))
governs *reasoning quality* — it types every piece of supplied context
into one of eight closed categories, four **authoritative**
(`requirement`, `acceptance_criteria`, `accepted_decision`,
`repository_policy`) and four **informational** (`implementation_feedback`,
`historical_context`, `pre_existing_risk_note`, `informal_discussion`),
with the explicit rule: **"Context focuses attention and supplies
provenance; it never lowers the evidence bar."** An unratified PR comment
cannot, by itself, found a finding no matter how much context is
available about it.

**Greptile** — **Verified capability**, the most explicitly documented
context mechanism among the five researched competitors: a three-phase
"codebase graph" (repository scanning → relationship mapping across
calls/imports/dependencies → graph storage), used to "follow the diff
outward through the graph — into callers, related files and git history."
This is availability of a specific, named mechanism; whether it changes
*reasoning quality* once available, as distinct from breadth of what's
retrievable, is `Not publicly specified`.

**CodeRabbit** — Vendor claim, a specific named mechanism rather than
generic marketing language: a "lightweight map of definitions and
references," commit-history mining for co-changing files, semantic
embeddings, and running linters/security analyzers alongside the LLM —
this is context *availability*; a distinction between availability and
reasoning quality is `Not publicly specified`.

**Qodo Merge** — Vendor claim: full-repository access beyond the diff,
"Review Standards" built from codebase/PR-history/requirements, and a
"Rule Miner" that "turns recurring patterns from your team's own PR
history into new enforced rules." Availability is documented; a
reasoning-quality distinction is `Not publicly specified`.

**Cursor Bugbot** — Vendor claim: reads `.cursor/rules/` and
`.cursor/BUGBOT.md` (team/project/learned/manual rules) and "can see
similar code elsewhere in your codebase." Availability documented;
reasoning-quality distinction `Not publicly specified`.

**GitHub Copilot code review** — Vendor claim: `.github/copilot-instructions.md`,
`AGENTS.md`, path-scoped instruction files, MCP servers, and "Copilot
Memory." Marketing language claims reviews are "grounded in your
repository... not generic best practices," but this is not backed by a
documented mechanism, so it is treated here as unverified marketing
language rather than a specific claim.

### 3. Candidate finding validation

*Does a finding have to survive an observation → claim → evidence →
causal-reasoning → disconfirmation chain before it becomes a reported
finding?*

**`code-review-skill`** — **Repository evidence.**
[`shared/policies/review-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-scope.md),
"Candidate-finding validation," states the packaged summary of the full
pipeline owned by
[`docs/candidate-finding-validation/candidate-finding-validation-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/candidate-finding-validation/candidate-finding-validation-model.md)
(design record for
[#382](https://github.com/amirbena/code-review-skill/issues/382)): an
observation is not yet a claim — promoting it requires naming the
violated contract/invariant, showing the causal chain from the reviewed
change to a concrete observable incorrect result, and, for a claimed
regression, a specific four-part regression evidence set; a comparison
between two or more usages additionally requires establishing they serve
the same semantic responsibility before the comparison can support a
claim; and "before a blocking candidate is accepted, actively try to
invalidate it against the available review context" (disconfirmation,
with four possible outcomes: `SURVIVES`/`DROPPED`/`DOWNGRADED`/`RECLASSIFIED`).
This feeds a separate, unified `confidence` field
([`docs/finding-confidence/finding-confidence-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/finding-confidence/finding-confidence-model.md),
design record for
[#178](https://github.com/amirbena/code-review-skill/issues/178)): a
closed five-value set (`confirmed`, `credible` — the default and floor —
`runtime-validation-unavailable`, `external-contract-unvalidated`,
`insufficient-context`), explicitly documented as "**never a probability
score**... It is a label," which rolls up runtime-reproduction state and
context provenance without ever lowering the evidence bar, the severity,
or the decision.

**CodeRabbit** — **Vendor claim**, the most explicit competitor-side
validation pipeline found: "a separate judge model scores each finding
against the gathered context and drops the ones it cannot ground," and
"CodeRabbit generates shell/Python checks... to confirm an assumption"
before including a finding, plus a learning loop that stores developer
corrections to suppress repeat false positives.

**Qodo Merge** — **Vendor claim**, comparably explicit: "Specialized
agents evaluate the change in parallel — correctness, standards
compliance, architecture, and risk — then a judge agent merges their
findings, removes duplicates, and filters out anything low-confidence
before it reaches the pull request."

**Greptile** — A per-comment "confidence score" is documented, but this
is a confidence *signal surfaced to the reader*, not a documented
pre-publication filtering/disconfirmation step. Whether low-confidence
candidates are suppressed before publication, or merely labeled, is
`Not publicly specified`.

**Cursor Bugbot, GitHub Copilot code review** — `Not publicly specified`.
Notably, GitHub's own Responsible Use documentation states the opposite
of a validation guarantee as a known limitation: "Copilot code review has
a risk of hallucination — it may highlight problems in reviewed code that
do not exist or are based on misunderstandings of the code."

### 4. Root-cause reasoning

*Does the engine distinguish a root cause from its downstream symptoms,
and avoid separate findings for one causal defect?*

**`code-review-skill`** — **Repository evidence.**
[`shared/policies/root-cause-consolidation.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/root-cause-consolidation.md)
defines a **shared root cause** as "a single defect-bearing element...
whose one incorrectness propagates to multiple call paths or sites, such
that one correction at that element resolves every manifestation," versus
**independent findings** where the same pattern is separately
re-implemented with no shared symbol — "A common theme is not a common
cause." Consolidation requires at least two positively-established
manifestation sites; the policy explicitly biases toward *not*
consolidating on weak evidence: **"Fail open toward separate findings"**
when confidence isn't there. A consolidated finding carries one identity,
one severity (the highest justified across its sites), and a required
**"affected locations"** list naming every known manifestation site,
enforced in
[`shared/templates/finding.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/templates/finding.md):
"a consolidated finding without it is not publishable."

**All five researched competitors** — `Not publicly specified`. Qodo
Merge's judge-agent "removes duplicates" is the closest documented
adjacent behavior, but that is cross-agent duplicate suppression across
its own parallel specialist agents, not a documented mechanism for
consolidating multiple symptom sites of one causal defect into a single
finding with an exhaustive location list.

### 5. Finding placement / locality

*Is a finding anchored at the actionable location an author must change,
or merely somewhere related to the symptom?*

**`code-review-skill`** — **Repository evidence.**
[`shared/templates/finding.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/templates/finding.md)
distinguishes three concepts: the evidence/detection location, the
canonical fix/action location, and the publication anchor. Deriving the
fix/action location follows causal-center reasoning — "when the claim is
about cause... anchor there, even when the failure is only observed
downstream" versus "when the claim is about unsafe handling of an
otherwise-valid upstream state... anchor at that downstream handling
site." For `github-pr-review`,
[`skills/github-pr-review/policies/finding-placement.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/finding-placement.md)
owns the publication step, with a fixed anchor-selection order that
evaluates GitHub inline-commentability **last**: "A lower line number or
a merely commentable diff line never outranks a semantically better
fix/action location." A consolidated root-cause finding (§4 above) is
placed in the review body with its full affected-locations list rather
than as one inline comment per site.

**All five researched competitors** — `Not publicly specified`.
CodeRabbit and Qodo document that a comment "points at a specific
file/line," and Greptile and Cursor Bugbot document similar
line-anchoring, but none document the logic for choosing an anchor when
the evidence location and the correct fix location diverge.

### 6. Evidence grounding

*What is the relationship between a claim and the repository evidence
that backs it?*

**`code-review-skill`** — **Repository evidence.** Findings must be
attributable to code evidence per
[`shared/policies/evidence.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/evidence.md),
and may additionally carry provenance from the typed contextual-evidence
model (§2 above), whose precision rules state: "Informational sources
cannot create findings" and "Severity is never imported from a source's
wording." A `requirement`/`acceptance_criteria`/`accepted_decision`/
`repository_policy` entry is authoritative; anything else (chat, PR
comments, background discussion) cannot by itself found a finding.

**CodeRabbit** — **Vendor claim**, the most explicit citation mechanism
documented among the five: reviews are said to come with "receipts" —
comments backed by both AI reasoning and the output of linters/security
scanners/generated verification scripts run alongside the model, rather
than model reasoning alone.

**Other four researched competitors** — `Not publicly specified` as a
named citation mechanism distinct from the general context-availability
claims already covered in §2.

### 7. Severity semantics

*Is severity distinguished from wording/tone, and what does each level
actually mean?*

**`code-review-skill`** — **Repository evidence**, verbatim from
[`shared/policies/severity.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/severity.md),
the single canonical source both Skills reference (neither defines its
own copy):

| Level | Meaning |
|---|---|
| **P0 — Critical / Blocking** | "Unsafe to merge... a serious security vulnerability, destructive data loss, a critical correctness failure, dangerous infrastructure behavior, a broken production-critical flow." "P0 should be rare and strongly evidence-backed." |
| **P1 — Significant / Blocking** | "Should normally be corrected before approval... a functional bug, a meaningful regression, a concurrency problem, a reliability defect, a contract violation, an unsafe edge case, an important missing test around changed behavior." |
| **P2 — Non-Blocking** | "A valid engineering improvement that does not independently block approval... a maintainability issue, a localized design weakness, avoidable complexity, a lower-risk test gap, a documentation inconsistency." "P2 must not be used for cosmetic noise." |

Severity is explicitly decoupled from wording: a repository convention or
emphatic phrasing ("must", "never", "always") "never, by themselves,
determine that finding's severity."

**Greptile** — **Vendor claim**, the most explicit published taxonomy
among the five: "P0 (Critical): Must fix before merging"; "P1 (High):
Should fix"; "P2 (Medium): Consider fixing" — a naming convention that
happens to align with `code-review-skill`'s own P0/P1/P2 labels, though
neither engine's meaning was derived from the other; this is coincidental
naming convergence, not a shared standard.

**Qodo Merge** — Severity-adjacent labels exist (a 1–5 "Review effort"
score, a "possible security issue" flag, category grouping) without a
page that formally defines a taxonomy's entry criteria.

**CodeRabbit, Cursor Bugbot, GitHub Copilot code review** — No formally
published severity taxonomy was found; severity-like labels appear
informally in some surfaces (e.g., Cursor's analytics fields), but a
defined meaning per level is `Not publicly specified`.

### 8. Decision / verdict derivation

*How do individual findings become an overall review decision, and is
that derivation deterministic?*

**`code-review-skill`** — **Repository evidence**, verbatim mechanical
formula from
[`shared/policies/severity.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/severity.md),
"Decision derivation (mechanical)":

```text
blocking_findings = { f in findings : severity(f) in {P0, P1} }

blocking_findings is empty      → clean/approved decision
                                    (REVIEW CLEAN local, Approve GitHub)
blocking_findings is non-empty  → blocking decision
                                    (CHANGES REQUIRED local,
                                     Request Changes GitHub)
```

"Only the P0 count and the P1 count feed this tally; the P2 count and the
total number of findings are never inputs to it." The policy explicitly
forbids inferring the decision from "how the finding set reads overall,
how strongly a finding is worded, or how many findings exist in total,"
and states this runs "exactly once per invocation, after the finding set
is finalized." A separate policy,
[`shared/policies/review-stopping-criteria.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-stopping-criteria.md),
can override the *rendered top-level outcome* to `REVIEW INCOMPLETE` when
coverage wasn't reached, without altering this underlying derivation.

We found **no public documentation of a comparable deterministic
severity-to-decision formula for any of the five researched competitors**
— this is stated as an absence of evidence, not as a claim that no such
logic exists internally. What each does document:

- **Cursor Bugbot** — Merge-blocking is explicitly **opt-in**: findings
  "default to `neutral`... If fail-on-unresolved-issues behavior is
  available for your organization, enable it."
- **GitHub Copilot code review** — Explicitly non-blocking by default:
  "By default, Copilot leaves a 'Comment' review... [it does] not count
  toward required approvals."
- **Greptile** — Documents an overall 0–5 "confidence rating" per PR,
  computed from "the severity and quantity of issues found, the
  complexity of changes, and how well the code aligns with... codebase
  patterns," with defined score meanings (5 = "Production ready" down to
  0–1 = "Critical problems") — a documented aggregation mechanism,
  though whether it drives an actual merge gate (a required check) or is
  purely informational is `Not publicly specified`.
- **CodeRabbit, Qodo Merge** — `Not publicly specified`.

### 9. Re-review / state handling

*Is the reviewed revision/SHA tracked explicitly, and does re-review
scope itself to the delta?*

**`code-review-skill`** — **Repository evidence.**
[`skills/local-code-review/policies/repository-state.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/repository-state.md)
computes a deterministic **staged delta fingerprint**:
`SHA-256(exact raw stdout bytes of "git diff --cached --raw -M -z")`,
used across separately-approved invocations to detect whether the staged
delta actually changed. A matching fingerprint is a safe short-circuit to
skip re-deriving reasoning and instead verify prior blocking findings
were resolved — but only after a separately-established precondition:
everything the review reasoning itself depends on (Skill, runbook,
policies, target repo's own instructions) is materially unchanged. The
policy is explicit that "the fingerprint must never be used to conclude
that unstaged or untracked state is unchanged." Separately,
[`shared/policies/runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/runtime-validation.md)
defines a per-finding **validation state** (from
[#128](https://github.com/amirbena/code-review-skill/issues/128)) —
`reasoned` (default), `runtime-confirmed`, or `attempted-inconclusive` —
which is explicitly "provenance, not a severity input" and never creates
a second decision path.

**CodeRabbit** — **Verified capability**, the most explicitly documented
delta-scoping among the five: `auto_incremental_review` (default `true`)
"re-reviews a PR after each new push, focusing on the commits added since
the last review," with an `auto_pause_after_reviewed_commits` control.

**Cursor Bugbot** — **Verified capability**: "Incremental review is the
default... Bugbot reviews only the commits pushed since its previous
review," configurable to run once per PR instead.

**GitHub Copilot code review** — Re-review is **opt-in** rather than
automatic, and GitHub's own documentation discloses a known duplicate-risk
gap rather than a guarantee: "When re-reviewing, Copilot may repeat
previous comments, even if you resolved or downvoted them."

**Qodo Merge** — A "Per commit" trigger updates "the same review comment
as new commits land"; explicit SHA-identity tracking and duplicate-avoidance
mechanics are `Not publicly specified`.

**Greptile** — Re-review is visible in product UI (a review counter,
manual re-trigger); the underlying delta-vs-full-rescan mechanism is `Not
publicly specified`.

### 10. Uncertainty discipline

*What happens when required evidence can't be established — does the
engine fail closed, or fill the gap?*

**`code-review-skill`** — **Repository evidence.** The clearest single
statement of this principle in the repository is
[`shared/policies/review-base-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-base-policy.md)'s
"Fail-closed on an unresolved base" (§1 above): "this policy emits
nothing — no finding, no invented branch name, and no placeholder naming
a guessed branch. Reporting a violation the evidence does not actually
support is worse than reporting nothing." The same discipline recurs
independently across the pipeline: `repository-expansion.md`
("[a]mbiguity resolves to load, never to skip" for context gathering, the
conservative direction); the contextual-evidence model, where an
unresolved ambiguity is "reported, never silently resolved"; and
`runtime-validation.md`, whose `attempted-inconclusive` and
`unavailable`/`skipped` outcome vocabulary is required to never collapse
into an implicit "not run" or an implicit pass.

**CodeRabbit, Qodo Merge** — Each documents a mechanism that functions
similarly in effect — CodeRabbit's judge model "drops [findings] it
cannot ground"; Qodo's judge agent "filters out anything low-confidence
before it reaches the pull request" — but neither is phrased as an
explicit, named fail-closed *principle* the way `code-review-skill`'s
policy text is; both read as a filtering step rather than a documented
discipline with a stated rationale.

**Greptile** — Surfaces uncertainty per-comment via a confidence score
rather than suppressing low-confidence output; no documentation states it
ever declines to comment for lack of evidence.

**Cursor Bugbot, GitHub Copilot code review** — `Not publicly specified`.
GitHub's Responsible Use page discloses the opposite risk as a known
limitation rather than a designed mitigation (§3 above).

### 11. Behavioral evaluation

*How is review quality actually measured — and by whom?*

**`code-review-skill`** — **Repository evidence**, with an important
distinction the repository itself draws. Two different things exist
under "testing":

- **Deterministic contract/drift tests** (`tests/unit/`, `tests/policy/`,
  `tests/reference/`) assert that packaged policy text matches its
  design-record source and that reference implementations behave per
  contract — these are CI-enforced today and run on every change, but
  they check **internal consistency of the specification**, never an
  LLM's actual review output. The benchmark README states this precisely:
  exercised via "deterministic structural assertion — never an LLM/rubric
  score."
- **Live-reviewer behavioral evaluation** — the benchmark harness under
  [`runtime_platform/benchmark/`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/README.md)
  (parent epic
  [#40](https://github.com/amirbena/code-review-skill/issues/40)/[#41](https://github.com/amirbena/code-review-skill/issues/41))
  defines match criteria
  ([`match-criteria.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/match-criteria.md),
  #54), missed/incorrect-finding counts
  ([`missed-and-incorrect-findings.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/missed-and-incorrect-findings.md),
  #55), severity accuracy — exact/over/under-severity classification —
  ([`severity-accuracy.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/severity-accuracy.md),
  #56, closed/shipped), and duplicate/same-root-cause noise
  ([`duplicate-noise.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/duplicate-noise.md),
  #57), run over a corpus of roughly 180 fixtures
  ([`benchmark/corpus/`](https://github.com/amirbena/code-review-skill/blob/main/benchmark/corpus/README.md)).
  Execution is split into Class 1 (automatic, repository-triggered —
  documented as **"currently unprovisioned, not further pursued"**) and
  Class 2 (maintainer-scheduled Claude Cloud Routines, with a concrete
  runner —
  [`cloud-routine-integration.md`](https://github.com/amirbena/code-review-skill/blob/main/benchmark/cloud-routine-integration.md)
  — that runs sentinel/comprehensive modes and persists results as GitHub
  issue comments, "never a contributor/merge prerequisite").

  We did **not** find a publicly published aggregate accuracy number
  (an F1, precision, or catch-rate figure) for `code-review-skill`
  comparable to what the vendors below publish — the metric
  *definitions* exist and Class 2 execution appears implemented, but no
  public rollup dashboard or number was located in this pass. This is
  stated as `Unknown / not verified`, not as evidence the number doesn't
  exist somewhere internal.

**Vendor-published quality evaluations found for the researched
competitors** (all vendor-run or vendor-commissioned; none independently
audited by this page):

- **Cursor Bugbot** — publishes a "resolution rate" methodology (whether
  a flagged bug was actually fixed by merge time, validated by
  spot-checking with PR authors); reports internal improvement from
  "52% to over 70%," plus an offline human-annotated "BugBench" set.
  States newer versions "caught more bugs without a comparable rise in
  false positives," with no FP-rate number given.
- **CodeRabbit** — cites the third-party "Martian" benchmark (~300,000
  PRs, Jan–Feb 2026, 10 tools): F1 = 51.2%, precision 49.2%, recall
  53.5%, described as the top score among the tools compared, with
  methodology and code stated as open source.
- **Qodo Merge** — publishes its own methodology (100 real merged PRs
  with injected bugs, 580 issues total, a six-stage pipeline including
  ground-truth double-verification, compared against seven other tools):
  F1 = 60.1%, with the highest recall among the compared tools at
  competitive precision; benchmark artifacts stated as public in Qodo's
  own GitHub organization.
- **Greptile** — publishes its own benchmark (50 real bugs across 5
  repos/languages, compared against Bugbot/Copilot/CodeRabbit/Graphite,
  all at default settings): an 82% catch rate, reported as 41% higher
  than the next-closest tool (Bugbot at 58%); false-positive counts are
  explicitly **not** published on this page.
- **GitHub Copilot code review** — states only that evaluation uses "a
  combination of industry-standard benchmarks... and internally developed
  evaluation suites," with no numbers or methodology disclosed.

Independent (non-vendor) benchmarks exist for some of these tools (for
example an OpenSSF CVE benchmark reporting different, generally lower
numbers than vendor-published figures) — these are noted in the sources
list below but are **independent evidence**, lower-confidence than a
primary vendor source, and are not used here to adjudicate between
vendor-published numbers.

The existence of a more explicit internal contract at `code-review-skill`
(§1–§10 above) does not, by itself, demonstrate better bug-detection
accuracy than any of these vendors — that would require a genuinely
comparable head-to-head evaluation, which does not exist here. Explicit
architecture and demonstrated behavioral quality are different claims;
this page can speak confidently to the first and has no comparable public
evidence for the second.

## Where `code-review-skill` makes an explicit choice that isn't publicly documented elsewhere

These are places where the repository states a specific reasoning rule
in policy text, and the corresponding rule was not found publicly
documented for any of the five researched competitors (marked
`Not publicly specified` above in each relevant dimension) — stated as an
observation about *documentation*, not as a claim that the underlying
capability is absent elsewhere:

- A deterministic severity-to-decision formula that runs exactly once,
  with an explicit, enumerable tally (§8).
- A named root-cause-consolidation pass with a required, exhaustive
  affected-locations list on any consolidated finding (§4).
- A fix/action-location derivation, separate from evidence location and
  publication anchor, that explicitly ranks GitHub inline-commentability
  *last* among placement criteria (§5).
- A closed, five-value `confidence` field that is explicitly documented
  as "never a probability score" (§3).
- A single, quotable fail-closed statement — "reporting a violation the
  evidence does not actually support is worse than reporting nothing" —
  applied consistently across the base-resolution, context-expansion, and
  runtime-validation policies (§10).

None of this is presented as proof that `code-review-skill` catches more
real bugs than these competitors — no such comparison exists (§11). It is
a statement about which reasoning rules are written down as explicit,
checkable policy versus rules that may or may not exist behind a
product's UI.

## Amazon Q Developer and Cursor Agent Review

**Amazon Q Developer code review** is being discontinued: AWS closed new
signups 2026-05-15, with end-of-support running 2026-04-30→2027-04-30,
steering customers to a separately-branded product ("Kiro"). See AWS's
own announcement:
[Amazon Q Developer end-of-support announcement](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/).
It was not re-researched for methodology in this pass given its wind-down
status; treat any prior-snapshot claims about it as stale.

**Cursor Agent Review** is Cursor's local, in-editor complement to
Bugbot's PR-side review, triggered after a commit or via `/agent-review`.
It shares Cursor's general rules system with Bugbot; methodology-specific
documentation distinct from Bugbot's (§1–§11 above) was not found in this
pass and remains `Not publicly specified`.

## Official sources used (fetched 2026-09-18 unless noted)

- **Cursor Bugbot** —
  [cursor.com/docs/bugbot](https://cursor.com/docs/bugbot),
  [cursor.com/blog/building-bugbot](https://cursor.com/blog/building-bugbot)
  (vendor blog, resolution-rate methodology).
- **GitHub Copilot code review** —
  [docs.github.com — copilot-code-review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review),
  [docs.github.com — responsible-use/code-review](https://docs.github.com/en/copilot/responsible-use/code-review).
- **CodeRabbit** —
  [docs.coderabbit.ai/configuration/auto-review](https://docs.coderabbit.ai/configuration/auto-review),
  [coderabbit.ai/blog — accurate AI code reviews on massive codebases](https://www.coderabbit.ai/blog/how-coderabbit-delivers-accurate-ai-code-reviews-on-massive-codebases),
  [coderabbit.ai/blog — Martian benchmark](https://www.coderabbit.ai/blog/coderabbit-tops-martian-code-review-benchmark)
  (vendor-promoted third-party benchmark).
- **Qodo Merge** —
  [docs.qodo.ai/code-review](https://docs.qodo.ai/code-review),
  [docs.qodo.ai — tools/review](https://docs.qodo.ai/qodo-documentation/qodo-merge/tools/tools-list/review),
  [qodo.ai/blog — real-world benchmark](https://www.qodo.ai/blog/how-we-built-a-real-world-benchmark-for-ai-code-review/).
- **Greptile** —
  [greptile.com/docs — graph-based codebase context](https://www.greptile.com/docs/how-greptile-works/graph-based-codebase-context),
  [greptile.com/docs — first PR review](https://www.greptile.com/docs/code-review/first-pr-review),
  [greptile.com/benchmarks](https://www.greptile.com/benchmarks) (July
  2025).
- **Amazon Q Developer** — fetched in a prior snapshot:
  [aws.amazon.com/blogs/devops — Amazon Q Developer end-of-support announcement](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/).
- **`code-review-skill`** — current repository state at commit `aa0d477`
  on `main`; every claim above cites its specific source file.

Rows or claims sourced only through aggregator/community summarization
rather than a directly fetched primary source are marked accordingly
above — treat them as lower-confidence and re-verify before relying on
them.

## This repository's own comparison document

This Wiki page is dated web research, refreshed periodically. The
repository's own
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md)
is permanent repository documentation explaining *why* these two Skills
exist as a governance layer, independent of any single vendor's current
feature set — read it for the durable argument; read this page for a
dated snapshot of specific competitors' publicly documented review
methodology.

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
| [[AI-Code-Review-Landscape]] | Neutral snapshot comparing this project's review engine and methodology against other AI code-review engines. |
| [[FAQ]] | Short, practical answers to common questions. |
