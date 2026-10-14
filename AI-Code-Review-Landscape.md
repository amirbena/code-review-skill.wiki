# AI Code Review Landscape

**Last updated: 2026-10-14.** A neutral comparison of how AI code-review
**engines** reason about and evaluate a change — not a ranking, a feature
matrix, or marketing for `code-review-skill`. It is Wiki-only explanatory
material; the repository is the canonical source for this project's
behavior, and
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md)
is the permanent companion document.

**What was re-verified when.** The `code-review-skill` column was
re-checked against `main` at commit `6df429b` on 2026-10-14 (previous
check: `0d5ec19`; no packaged policy under `shared/` or `skills/` changed
in between). Competitor facts are of **two ages**:

- **Refreshed 2026-10-14** from official vendor documentation, for
  *cross-repository context* (§2) and *specialist depth* (§12) only —
  these are marked "(2026-10-14)" below.
- **Unrefreshed — last fetched 2026-09-18** for everything else (all other
  rows and sections). Those facts were *not* re-fetched; vendors change
  monthly, so re-verify against current docs before relying on them.

## Summary

Cells use four evidence strengths that are different in kind, not points
on one scale: **Contract** (explicit policy text in this repository),
**Documented** (vendor documentation), **Vendor claim** (marketing or a
vendor-run study), and **`Not publicly specified`**. The last does *not*
mean the behavior is absent — only that public material does not
establish it.

| Dimension | `code-review-skill` | Cursor Bugbot | Copilot code review | CodeRabbit | Qodo Merge | Greptile |
|---|---|---|---|---|---|---|
| 1. Review target | Contract — resolved base, fail-closed, P0 on mismatch | Documented — default base branch | `Not publicly specified` | Documented — incremental per push | Documented — per-commit trigger | `Not publicly specified` |
| 2. Context | Contract — bounded expansion, typed authoritative/informational evidence, opt-in read-only cross-repository evidence | Documented — rule files, similar code; cross-repo `Not publicly specified` (2026-10-14) | Documented — instruction files, memory; analyzes "your entire repository"; cross-repo `Not publicly specified` (2026-10-14) | Documented — definition/reference map; **linked repositories** (2026-10-14) | Documented — full-repo access, mined rules; **cross-repo review, Beta** (2026-10-14) | Documented — codebase graph; **Repo Clusters** (2026-10-14) |
| 3. Finding validation | Contract — gated observation→claim→evidence→disconfirmation, closed `confidence` field | `Not publicly specified` | Hallucination risk disclosed | Documented — judge model, generated checks | Documented — specialist agents + judge | Confidence score shown; filtering unspecified |
| 4. Root cause and consolidation | Contract — shared-root-cause bar, required "affected locations" | `Not publicly specified` | `Not publicly specified` | `Not publicly specified` | Cross-agent dedup only | `Not publicly specified` |
| 5. Placement | Contract — fix location first, inline-commentability last | Documented — "exact location" | `Not publicly specified` | Documented — specific span | Documented — file/line | Documented — inline at lines |
| 6. Evidence grounding | Contract — code-attributable; informational sources can't create findings | `Not publicly specified` | `Not publicly specified` | Vendor claim — "receipts" | `Not publicly specified` | `Not publicly specified` |
| 7. Severity | Contract — P0/P1/P2 with entry criteria | None found | None found | Informal labels | 1–5 effort + security flag | Documented — own P0/P1/P2 |
| 8. Decision | Contract — deterministic P0/P1 tally, once, plus a read-only verdict-consistency check | Documented — blocking opt-in | Documented — comment-only by default | `Not publicly specified` | `Not publicly specified` | Documented — 0–5 PR score; gate use unspecified |
| 9. Re-review | Contract — SHA-based delta, stable finding identity and lifecycle | Verified — incremental | Documented — opt-in, duplicate risk disclosed | Verified — incremental | Documented — per-commit update | UI-level re-trigger only |
| 10. Uncertainty | Contract — named fail-closed principle | `Not publicly specified` | Risk disclosed, no mitigation | Filtering step | Filtering step | Confidence score, not suppressed |
| 11. Quality measurement | Contract tests + benchmark pipeline; no public accuracy number | Vendor claim — "resolution rate" | Vendor claim — no numbers | Vendor-promoted: F1 51.2% | Vendor benchmark: F1 60.1% | Vendor benchmark: 82% catch rate |
| 12. Specialist depth | Contract — signal-triggered passes: deployment/infra, engineering design, dependency trees, code hygiene | Documented — path-scoped rules, incl. a TODO/FIXME example; IaC and design-doc review `Not publicly specified` (2026-10-14) | Documented — path-specific instruction files; IaC and design-doc review `Not publicly specified` (2026-10-14) | Documented — **built-in IaC/CI scanners** (Checkov on by default, Trivy, TFLint, Hadolint, actionlint, zizmor); security architecture review (beta); design-doc review `Not publicly specified` (2026-10-14) | Documented — Review Standards; IaC and design-doc review `Not publicly specified` (2026-10-14) | Documented — custom rules; IaC and design-doc review `Not publicly specified` (2026-10-14) |

An explicit contract does not demonstrate better bug-detection accuracy:
no head-to-head comparison between `code-review-skill` and any engine here
exists (see §11). Rows 2 and 12 competitor cells were refreshed on
2026-10-14 from official documentation; "`Not publicly specified`" there
means the vendor pages read do not describe the behavior, not that it is
absent (see §2 and §12). Cursor Agent Review and Amazon Q Developer are omitted
from the table (see the end of this page).

## Scope

The question is **how an engine reasons about a change**, so IDE UX,
dashboards, pricing, SaaS integrations, setup, access controls, autofix,
and general coding-agent ability are out of scope — none is evidence that
findings are correct, grounded, well placed, or correctly weighted. Two
easy conflations: *connectivity* to external context (can it read a Jira
ticket?) is not *reasoning quality* over supplied context, and *autofix*
is not review quality.

`code-review-skill` is not a hosted product. It is two portable
agent-skill definitions — Markdown/YAML policy files
([`AGENTS.md`](https://github.com/amirbena/code-review-skill/blob/main/AGENTS.md), [`shared/policies/`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies))
— run inside an existing agent runtime (Claude Code, Codex, Cursor, or
another Agent Skills host). That differs on deployment but not on the
question here: whether review reasoning is well specified and grounded.

Labels: **Repository evidence** (a cited file in this repo), **Verified
capability** and **Vendor claim** (vendor documentation, fetched
2026-09-18, or 2026-10-14 where a cell says so), **Independent evidence** (third party, lower confidence), and
**`Not publicly specified`**. No section ranks or scores engines.

## Review pipeline in this repository

```text
Review target / base resolution   shared/policies/review-base-policy.md
  ↓
Context reasoning                 repository-expansion.md, docs/review-context/,
                                  workspace-sibling-context.md (opt-in)
  ↓
Candidate finding validation      review-scope.md, docs/candidate-finding-validation/
  ↓
Root-cause consolidation          root-cause-consolidation.md
  ↓
Finding placement                 shared/templates/finding.md, finding-placement.md
  ↓
Severity → deterministic decision severity.md, verdict-consistency.md
  ↓
Output / publication              shared/templates/finding.md, review-output.md
```

A conceptual model of owning policy files, not a literal execution trace.

## Dimensions

### 1. Review target

**`code-review-skill`** — [`review-base-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-base-policy.md)
resolves the base from the target repo's own `AGENTS.md`/`CLAUDE.md`/
contribution guide, else its configured default branch; a wrong base is
one blocking P0 reported first. `HEAD` is never substituted as the base.
If the base can't be resolved the policy **fails closed** and emits
nothing. `github-pr-review` uses the PR's declared base ref.

**Others** — Bugbot compares against the default base branch; CodeRabbit
and Qodo review incrementally per push/commit. Wrong-base and force-push
handling is `Not publicly specified` for all; Copilot and Greptile
publish no base-resolution mechanics.

### 2. Context

**`code-review-skill`** — Two separate mechanisms. [`repository-expansion.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/repository-expansion.md)
governs *availability*: four triggers (call-site, interface/contract,
migration/schema, config-consumer), each investigated in bounded rings
sized by change risk — "a ceiling, not a target." The
[contextual-evidence model](https://github.com/amirbena/code-review-skill/blob/main/docs/review-context/contextual-evidence-model.md)
governs *reasoning quality*: every supplied item is typed as authoritative
(`requirement`, `acceptance_criteria`, `accepted_decision`,
`repository_policy`) or informational (implementation feedback, history,
pre-existing risk, informal discussion). Rule: context "never lowers the
evidence bar."

Three opt-in, read-only extensions reach *beyond* the Review Target when
the caller explicitly authorizes them, and none changes severity, finding
identity, or the Decision:

- [Multi-repository Review Target](https://github.com/amirbena/code-review-skill/blob/main/docs/features/multi-repository-review-target.md)
  — a caller-named list of local repositories reviewed as one target, each
  finding anchored in its own repository.
- [External contract context](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/external-contract-context.md)
  (`local-code-review` only) — a contract change can be checked against a
  repository outside the target at an explicitly **pinned commit**, read
  from the object database, bounded (20 files / 256 KiB each / 1 MiB total).
  The external repository is evidence only; no finding is ever located in
  it. If it is unavailable, the finding keeps `external-contract-unvalidated`
  or `insufficient-context` and is never upgraded to a breakage claim.
- [Workspace sibling context](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/workspace-sibling-context.md)
  (both Skills) — with a caller-supplied workspace grant, one bounded
  read of a sibling repository can resolve one specific unresolved
  question before it becomes a Context gap or a question to the engineer.
  Core rule: "Local evidence may nominate where to look; only the
  caller-authorized workspace determines where the reviewer is allowed to
  look." No grant, nothing loads.

**Others** — All document context *availability*: Greptile's codebase
graph is the most explicit; CodeRabbit maps definitions/references and
mines commit history; Qodo reads the full repo and mines rules from PR
history; Bugbot reads `.cursor/` rules; Copilot reads instruction files and
memory (its "grounded in your repository" claim has no documented
mechanism). None documents a reasoning-quality distinction.

**Cross-repository context of other engines (verified 2026-10-14, official
documentation).** Three engines document it, and they are further along on
convenience than the opt-in extensions above:

- **CodeRabbit** —
  [Multi-Repo Analysis](https://docs.coderabbit.ai/knowledge-base/multi-repo-analysis.md)
  states it "can detect breaking changes, API mismatches, and dependency
  issues that cross repository boundaries." Linked repositories are set in
  `.coderabbit.yaml` (`knowledge_base.linked_repositories`, up to 20
  entries, plan-dependent) or the web UI; automatic linking is documented as
  Team plan and above. By default a linked repository is read at its default
  branch; a PR description can name a branch or PR, and
  `owner/repo@FULL_SHA` selects a fixed commit.
- **Qodo Merge** —
  [Cross-repo review](https://docs.qodo.ai/governance/cross-repo-code-review)
  (marked Beta) says relationships are "discovered automatically by Qodo or
  defined manually by your team," and a review runs when a PR modifies a
  component a relationship covers. A breaking change yields a `Cross-repo`
  finding that links to the affected lines in the related repository. The
  page states no limits, plan, or pinning mechanism beyond defaulting to the
  related repository's main branch and accepting a branch or PR link in the
  PR description — those are `Not publicly specified`.
- **Greptile** —
  [Cross Repo Context](https://www.greptile.com/docs/code-review/cross-repo-context.md)
  groups related repositories into a Repo Cluster (at least 2, up to 20 GB
  total); Greptile "clones the other members read-only" as reviewer
  context, and `context.repos` in `.greptile/config.json` is the per-repo
  equivalent. The page does not say what the context is used to detect.
- **Bugbot** and **Copilot code review** — the pages read describe
  per-repository review (Copilot: "your entire repository"); a
  cross-repository context feature is `Not publicly specified` there. That
  is a documentation observation, not evidence of absence. (Bugbot's admin
  API can enable the product across many repositories, which is
  provisioning, not cross-repo context.)

Where this repository differs is the *boundary model*, not the existence of
the feature: the extensions above are explicit-grant or explicit-pin only
(no automatic relationship discovery), and the external repository can
never host a finding. Whether that is preferable depends on the team; the
others' automatic linking is more convenient, and this page does not claim
either catches more real breakages.

### 3. Candidate finding validation

**`code-review-skill`** — [`review-scope.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-scope.md)
requires an observation to name the violated contract, show a causal chain
to a concrete incorrect result, and (for regressions) a four-part evidence
set; blocking candidates are actively disconfirmed (`SURVIVES`/`DROPPED`/
`DOWNGRADED`/`RECLASSIFIED`). A separate closed `confidence` field
(`confirmed`, `credible` as default and floor, `runtime-validation-unavailable`,
`external-contract-unvalidated`, `insufficient-context`) is "never a
probability score" and never changes severity or the decision. Design
records: [candidate-finding-validation](https://github.com/amirbena/code-review-skill/blob/main/docs/candidate-finding-validation/candidate-finding-validation-model.md),
[finding-confidence](https://github.com/amirbena/code-review-skill/blob/main/docs/finding-confidence/finding-confidence-model.md).

**Others** — CodeRabbit (vendor claim): a judge model drops findings it
cannot ground and generated checks confirm assumptions. Qodo (vendor
claim): parallel specialist agents, then a judge that merges and filters
low-confidence findings. Greptile surfaces a per-comment confidence score;
pre-publication filtering is unspecified. Bugbot: `Not publicly
specified`. Copilot's docs disclose a hallucination risk instead.

### 4. Root cause and consolidation

**`code-review-skill`** — [`root-cause-consolidation.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/root-cause-consolidation.md)
merges findings only when one defect-bearing element causes at least two
established manifestations ("a common theme is not a common cause") and
**fails open toward separate findings** on weak evidence. A consolidated
finding keeps one identity, the highest justified severity, and a required
**affected locations** list; without it, it is not publishable.

**Others** — `Not publicly specified`. Qodo's judge removes duplicates
across its own agents, which is not multi-site consolidation of one
defect.

### 5. Placement

**`code-review-skill`** — [`finding.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/templates/finding.md)
separates the evidence location, the canonical fix/action location, and
the publication anchor. The fix location follows causal-center reasoning.
[`finding-placement.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/finding-placement.md)
ranks GitHub inline-commentability **last**: a commentable line "never
outranks a semantically better fix/action location." Consolidated findings
go in the review body with their full location list.

**Others** — All four that document anchoring say comments point at a
file/line or span; none documents how an anchor is chosen when evidence
and fix locations diverge.

### 6. Evidence grounding

**`code-review-skill`** — Findings must be attributable to code evidence
([`evidence.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/evidence.md)). "Informational sources
cannot create findings," and severity is "never imported from a source's
wording."

**Others** — CodeRabbit (vendor claim) says reviews carry "receipts":
reasoning plus linter, scanner, or generated-check output. The rest have no
distinct named mechanism.

### 7. Severity

**`code-review-skill`** — One canonical source,
[`severity.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/severity.md):

| Level | Meaning |
|---|---|
| **P0 — Blocking** | Unsafe to merge: serious vulnerability, destructive data loss, critical correctness failure. "Should be rare and strongly evidence-backed." |
| **P1 — Blocking** | Should normally be fixed before approval: functional bug, meaningful regression, contract violation, missing test around changed behavior. |
| **P2 — Non-blocking** | Valid improvement that does not block: maintainability, localized design weakness. "Must not be used for cosmetic noise." |

Emphatic wording ("must", "never") does not itself set severity.
[Code hygiene](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/code-hygiene.md)
observations (§12) sit outside this scale: severity-less by default, at
most 3, never counted toward the Decision, and never P0 or P1.

**Others** — Greptile publishes its own P0/P1/P2 with stated meanings
(coincidental naming overlap, not a shared standard). Qodo has a 1–5 effort
score and a security flag with no formal taxonomy. CodeRabbit, Bugbot, and
Copilot: no published taxonomy found.

### 8. Decision

**`code-review-skill`** — A mechanical formula in `severity.md`:

```text
blocking_findings = { f : severity(f) in {P0, P1} }
empty      → clean decision    (REVIEW CLEAN local, Approve GitHub)
non-empty  → blocking decision (CHANGES REQUIRED local, Request Changes GitHub)
```

Only the P0 and P1 counts are inputs; wording and total finding count never
are, and it runs once after findings are final.
[`review-stopping-criteria.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/review-stopping-criteria.md)
can render `REVIEW INCOMPLETE` when coverage wasn't reached, without
changing the derivation. A read-only comparator
([`verdict-consistency.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/verdict-consistency.md))
checks the rendered or submitted decision against the derived one just
before output; it can't derive or override a decision.

**Others** — No comparable formula is publicly documented (an absence of
evidence). Bugbot's merge-blocking is opt-in; Copilot leaves a "Comment"
review that doesn't count toward required approvals; Greptile documents a
0–5 PR score, with gate use unspecified; CodeRabbit and Qodo: `Not
publicly specified`.

### 9. Re-review

**`code-review-skill`** — Three layers. (1) A reviewer delta boundary,
`previously reviewed SHA → current HEAD`
([`reviewer-delta-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/reviewer-delta-review.md)).
(2) [`stateful-delta-rereview.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/stateful-delta-rereview.md):
when reliable prior state exists, current findings are matched to prior
ones by deterministic identity (`fid_v1_…` `stable_id`) and moved through a
finding lifecycle; otherwise it is a normal full review. Severity and the
decision are unaffected. (3) For local review,
[`repository-state.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/repository-state.md)
computes a staged-delta fingerprint, `SHA-256(git diff --cached --raw -M -z)`,
as a short-circuit only when the review's own inputs are unchanged. It is
never used to conclude that unstaged or untracked state is unchanged. A
separate runtime-validation state (`reasoned`, `runtime-confirmed`,
`attempted-inconclusive`) is provenance, not a severity input.

**Others** — CodeRabbit and Bugbot (verified): incremental review of
commits since the last review by default. Copilot: opt-in, and it "may
repeat previous comments." Qodo: per-commit comment update, identity
tracking unspecified. Greptile: UI re-trigger only.

### 10. Uncertainty

**`code-review-skill`** — The clearest statement is in `review-base-policy.md`:
emit nothing rather than a finding "the evidence does not actually
support." The same discipline recurs in context expansion ("ambiguity
resolves to load, never to skip"), the contextual-evidence model
(ambiguity "reported, never silently resolved"), and runtime validation
(outcomes never collapse into an implicit pass).

**Others** — CodeRabbit's and Qodo's judge steps drop ungrounded or
low-confidence findings, but neither is a named principle. Greptile
surfaces a score instead of suppressing. Bugbot and Copilot: unspecified
(Copilot discloses the opposite risk).

### 11. Quality measurement

**`code-review-skill`** — Two different things:

- **Deterministic contract tests** (`tests/`) check that packaged policy
  matches its design record and that reference implementations behave per
  contract. They are CI-enforced and check the *specification*, never an
  LLM's review output.
- **A live-reviewer benchmark** under
  [`runtime_platform/benchmark/`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/README.md)
  over a curated fixture corpus ([`benchmark/corpus/`](https://github.com/amirbena/code-review-skill/blob/main/benchmark/corpus/README.md)).
  Metrics: [match criteria](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/match-criteria.md),
  missed/incorrect findings, severity accuracy, duplicate noise, and a
  [citation-existence check](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/citation-fidelity.md)
  for fabricated files, lines, or symbols. Execution is Class 2
  (maintainer-scheduled Claude Cloud Routines, sentinel and comprehensive
  lanes; [`cloud-routine-integration.md`](https://github.com/amirbena/code-review-skill/blob/main/benchmark/cloud-routine-integration.md))
  and never a contributor or merge prerequisite. Class 1 (automatic,
  repository-triggered) is documented as unprovisioned and not pursued.
  The run seals a result record; a separate publication-only workflow
  ([`publication-cli.md`](https://github.com/amirbena/code-review-skill/blob/main/runtime_platform/benchmark/publication-cli.md))
  reconciles it into GitHub issues, and a watchdog flags missed runs.

  No published aggregate accuracy figure (F1, precision, catch rate) was
  located for `code-review-skill`. That is `Unknown / not verified`, not a
  claim that none exists.

**Vendor-published evaluations** (vendor-run, not audited here):

- **Cursor Bugbot** — "resolution rate" (was a flagged bug fixed by merge),
  internal 52%→70%+; no false-positive rate.
- **CodeRabbit** — third-party "Martian" benchmark (~300,000 PRs, 10
  tools): F1 51.2%, precision 49.2%, recall 53.5%.
- **Qodo Merge** — own method (100 merged PRs, 580 injected issues, 7 other
  tools): F1 60.1%, highest recall of those compared.
- **Greptile** — own 50-bug, 5-repo set: 82% catch rate vs Bugbot's 58%;
  false positives not published.
- **Copilot code review** — "industry-standard and internal" benchmarks,
  no numbers or method.

Independent benchmarks (e.g. an OpenSSF CVE benchmark) report generally
lower numbers than vendor figures; they are lower-confidence and aren't used
to adjudicate between vendors.

### 12. Specialist depth

Added 2026-10-14; competitor facts below verified from official
documentation on 2026-10-14. "`Not publicly specified`" means the pages read
do not describe the behavior; nothing below claims the other engines lack
comparable behavior.

**`code-review-skill`** — Beyond the base pass, four shared policies engage
**conditionally and automatically** (no invocation option) in both Skills,
and only on a behavioral signal in the change — never on a file type, path,
or name alone:

- [`deployment-infrastructure-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/deployment-infrastructure-deepening.md)
  — for changes to how an application is deployed or run (Kubernetes, Helm,
  Argo CD, Docker, Terraform, Jenkins, GitHub Actions). It reasons about the
  diff together with the unchanged files that define or consume the same
  names, ports, keys, and settings. Supplied validation output (such as a
  `terraform plan`) is accepted only when recognizably complete and tied to
  Base/Head; otherwise it is a Context gap, and it can support a finding but
  never make it `confirmed` alone. Running a validator is optional and gated
  by the runtime-validation boundary. It does not guarantee a deployment
  succeeds.
- [`engineering-design-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/engineering-design-deepening.md)
  — for HLDs, ADRs, RFCs, and design docs in the change. It checks whether
  the proposed mechanism can do what it claims, whether statements about
  existing code are true, and whether design and code agree. A statement is
  an *accepted decision* only when something outside the change says so; a
  document the change itself marks "Accepted" is still a proposal. There is
  no approval or readiness verdict.
- [`dependency-tree-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/dependency-tree-inspection.md)
  — opt-in. When a change alters what resolves (for example a BOM bump), the
  build tool's own Base and Head dependency trees can be used as evidence,
  either run with user approval where execution policy allows, or supplied
  by the user. Missing or mismatched output is a Context gap, never a clean
  tree and never a finding.
- [`code-hygiene.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/code-hygiene.md)
  — two narrow checks on touched lines: obsolete, redundant, or
  uninformative issue-tracker references in comments, and variable names that
  hide intent where the code supports exactly one clearer name. Default
  output is a severity-less observation outside the Decision.

All four reuse the existing severity, `confidence`, and Context-gap
vocabulary; none adds a new severity or a new decision input.

**Others (verified 2026-10-14)** — The shape differs: other engines mostly
offer user-configured rules and scanners, where these four are fixed,
signal-triggered reasoning policies.

- **Deployment and infrastructure** — **CodeRabbit** documents built-in
  scanners: its [tool catalog](https://docs.coderabbit.ai/tools/list.md)
  lists Checkov and Trivy (IaC, also applied to Kubernetes, Helm, and
  Docker), TFLint (Terraform), Hadolint (Dockerfiles), and actionlint and
  zizmor (GitHub Actions); [Checkov](https://docs.coderabbit.ai/tools/checkov.md)
  "is enabled by default" and runs on files such as `.tf`, `.yaml`,
  `.bicep`, and `Dockerfile`. This is deterministic scanner coverage this
  repository does not bundle: the deployment policy reasons over the diff
  plus unchanged files that define or consume the same names and settings,
  and treats any validator output as evidence, never a verdict. No
  Kubernetes-specific tool appears in CodeRabbit's catalog. For Bugbot,
  Copilot, Qodo, and Greptile, the pages read do not describe
  infrastructure-change review (Greptile's infrastructure pages concern
  self-hosting Greptile itself) — `Not publicly specified`.
- **Engineering design** — **CodeRabbit** documents a
  [Security Architecture Review](https://docs.coderabbit.ai/security/architecture-review.md)
  ("a security-first assessment of architecture-level changes in a pull
  request"), labeled beta and available on the Advanced plan; it evaluates
  "the reviewed diff using the codebase context available to CodeRabbit,"
  and the page does not mention design documents or ADRs. Its
  [Plan](https://docs.coderabbit.ai/plan) feature generates plans from
  designs, which is not review of a design. Qodo's
  [overview](https://docs.qodo.ai/code-review/overview) lists "Requirement
  gaps" and "UX deviations" findings, which check a change against a linked
  spec or design. Review of an HLD, ADR, or RFC inside the change is
  `Not publicly specified` for all five.
- **Dependency trees** — not examined for any competitor; unknown.
- **Code hygiene and path-scoped rules** — **Bugbot**
  ([docs](https://cursor.com/docs/bugbot)): `.cursor/BUGBOT.md` files and
  glob-scoped rules; its example rule flags TODO/FIXME comments and asks
  for an issue reference. **Copilot**
  ([docs](https://docs.github.com/en/copilot/concepts/agents/code-review)):
  path-specific `*.instructions.md` files under `.github/instructions/`.
  **Qodo**: Review Standards built from the codebase, PR history, and
  requirements. **Greptile**
  ([custom rules](https://www.greptile.com/docs/how-greptile-works/custom-rules.md)):
  rules that enforce an organization's practices on all pull requests.
  CodeRabbit's path-scoped instructions were not re-read in this update.
  These are
  *user-configured* rule systems. This repository's hygiene pass is two
  fixed, narrow checks with no configuration; neither model is shown here
  to be more accurate.

## Where this repository states an explicit rule not found documented elsewhere

An observation about *documentation*, not about capability:

- A deterministic severity-to-decision formula that runs once (§8).
- A root-cause consolidation pass with a required affected-locations list (§4).
- A fix-location derivation that ranks inline-commentability last (§5).
- A closed `confidence` field documented as "never a probability score" (§3).
- A single fail-closed principle applied across base resolution, context
  expansion, and runtime validation (§10).
- Opt-in cross-repository evidence that is pinned or grant-bounded and can
  never host a finding (§2). Cross-repository context itself is documented
  by CodeRabbit, Qodo, and Greptile; only this boundary model is specific.
- A "a change cannot accept its own design" rule for design documents (§12).
- Signal-triggered specialist passes that reuse the existing severity and
  Decision, rather than separate scanners or configured rules (§12) — an
  architectural difference, not a coverage advantage: CodeRabbit documents
  more built-in IaC scanners than this repository bundles.

None of this shows `code-review-skill` catches more real bugs; no such
comparison exists.

## Amazon Q Developer and Cursor Agent Review

**Amazon Q Developer code review** is being discontinued (new signups
closed 2026-05-15; end-of-support through 2027-04-30; customers steered to
Kiro). See [AWS's announcement](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/).
Treat earlier claims about it as stale.

**Cursor Agent Review** is Cursor's local in-editor complement to Bugbot,
sharing its rules system. No methodology documentation distinct from
Bugbot's was found; it remains `Not publicly specified`.

## Sources

### Refreshed 2026-10-14 (official documentation, re-read before this update)

- **Cross-repository context** — CodeRabbit [Multi-Repo Analysis](https://docs.coderabbit.ai/knowledge-base/multi-repo-analysis.md); Qodo [Cross-repo review](https://docs.qodo.ai/governance/cross-repo-code-review); Greptile [Cross Repo Context](https://www.greptile.com/docs/code-review/cross-repo-context.md)
- **Specialist depth** — CodeRabbit [tool catalog](https://docs.coderabbit.ai/tools/list.md), [Checkov](https://docs.coderabbit.ai/tools/checkov.md), [Security Architecture Review](https://docs.coderabbit.ai/security/architecture-review.md); Qodo [overview](https://docs.qodo.ai/code-review/overview); Bugbot [docs](https://cursor.com/docs/bugbot); Copilot [code review](https://docs.github.com/en/copilot/concepts/agents/code-review); Greptile [custom rules](https://www.greptile.com/docs/how-greptile-works/custom-rules.md)

### Unrefreshed — vendor docs fetched 2026-09-18, not re-fetched

- **Cursor Bugbot** — [docs](https://cursor.com/docs/bugbot), [building Bugbot](https://cursor.com/blog/building-bugbot)
- **Copilot code review** — [how-to](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review), [responsible use](https://docs.github.com/en/copilot/responsible-use/code-review)
- **CodeRabbit** — [auto-review](https://docs.coderabbit.ai/configuration/auto-review), [accurate reviews](https://www.coderabbit.ai/blog/how-coderabbit-delivers-accurate-ai-code-reviews-on-massive-codebases), [Martian benchmark](https://www.coderabbit.ai/blog/coderabbit-tops-martian-code-review-benchmark)
- **Qodo Merge** — [docs](https://docs.qodo.ai/code-review), [review tool](https://docs.qodo.ai/qodo-documentation/qodo-merge/tools/tools-list/review), [benchmark](https://www.qodo.ai/blog/how-we-built-a-real-world-benchmark-for-ai-code-review/)
- **Greptile** — [codebase graph](https://www.greptile.com/docs/how-greptile-works/graph-based-codebase-context), [first PR review](https://www.greptile.com/docs/code-review/first-pr-review), [benchmarks](https://www.greptile.com/benchmarks)
- **`code-review-skill`** — `main` at commit `6df429b` (2026-10-14); each claim cites its file.

Claims sourced only through aggregators are lower-confidence — re-verify.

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
| [[AI-Code-Review-Landscape]] | Neutral snapshot comparing this project's review engine and methodology against other AI code-review engines. |
| [[FAQ]] | Short, practical answers to common questions. |
