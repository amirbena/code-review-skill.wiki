# Feature Pages

One lightweight Wiki page per mature, user-visible capability of either
Skill — what it does, why it exists, when it applies, and where its
canonical source lives. This index lists every feature page that exists
today and the reusable template they all follow.

## Canonical/Wiki boundary

**A feature page never duplicates
[`shared/policies/*`](https://github.com/amirbena/code-review-skill/tree/main/shared/policies)
or a Skill's own `policies/*` semantics; it summarizes and links.**
Contracts, exact behavior, schemas, and options stay in the repository —
a feature page is discovery and orientation only. This is the same rule
[[Repository-Documentation-Map]] states for the Wiki as a whole, applied
specifically to this pattern: if a feature page and its canonical source
ever appear to disagree, the canonical source is correct and the page has
a bug.

## The feature pages

| Feature page | Feature (`docs/features/`) | Skill(s) | Default / conditional / requested | Canonical semantics |
|---|---|---|---|---|
| [[Feature-Runtime-Validation-Evidence]] | [`runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/runtime-validation.md) | both | conditional — needs a declared command or an eligible suspected finding **and** a verified isolation boundary, or an explicit out-of-band trusted-host authorization when isolation is unavailable; admitted repository test commands run on the host by default, sandbox-only on explicit request | [`runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/runtime-validation.md) · [`trusted-host-execution.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/trusted-host-execution.md) |
| [[Feature-Requirement-Coverage]] | [`requirement-coverage.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/requirement-coverage.md) | both | conditional — activates only when authoritative requirements or acceptance criteria are supplied | [`requirement-coverage.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/requirement-coverage.md) |
| [[Feature-Review-Execution-Telemetry]] | What a review records about what it inspected, and why that is not benchmark ground truth. |
| [[Feature-Delta-Re-Review]] | [`delta-re-review.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/delta-re-review.md) | `github-pr-review` (local review reconciles a PR reference instead) | conditional — same reviewer + a reliable prior reviewed SHA | [`reviewer-delta-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/reviewer-delta-review.md) |
| [[Feature-GitHub-Publication-and-Authorization]] | [`github-review-publication.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/github-review-publication.md) | `github-pr-review` | default is non-mutating `PASSIVE`; an explicit `ACTIVE` request is itself sufficient authorization to publish, subject to reviewer independence + GitHub permission | [`review-action-authorization.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-action-authorization.md) |
| [[Feature-GitHub-Merge-Enforcement]] | [`github-merge-enforcement.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/github-merge-enforcement.md) | `github-pr-review` | status publication optional; enforcement detection read-only; required-check setup **off** and only on an explicit user request (a review never authorizes it) plus `ACTIVE` mode and reviewer independence | [`review-status-enforcement.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-status-enforcement.md) |
| [[Feature-Human-Style-Review-Output]] | [`human-review-output.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/human-review-output.md) | both | explicitly requested in natural language; presentation only | [`invocation-options.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/invocation-options.md) |
| [[Feature-Multi-Repository-Review-Target]] | [`multi-repository-review-target.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/multi-repository-review-target.md) | `local-code-review` | conditional — activates only when the caller explicitly supplies 2 or more local repository roots; fewer than 2 is unchanged behavior | [`multi-repository-review-target.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/multi-repository-review-target.md) |
| [[Feature-Human-Reasoning-Checkpoint]] | [`reasoning-checkpoint.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/reasoning-checkpoint.md) | both | conditional — evidence-driven and fail-closed; no invocation option; omitted entirely when no anchorable question exists | [`reasoning-checkpoint.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/reasoning-checkpoint.md) |
| [[Feature-Relationship-Aware-Context]] | [`repository-intelligence/`](https://github.com/amirbena/code-review-skill/tree/main/docs/repository-intelligence/README.md) (design records; the capability catalog row is in [`docs/features/README.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/README.md)) | both | always on for relationship questions a fired trigger raises; the host-declared `relationship-query` capability is optional and falls back to repository search when absent or unable to answer | [`repository-expansion.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/repository-expansion.md) |
| [[Feature-Rendered-UI-Inspection]] | [`rendered-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/rendered-inspection.md) | both | conditional and automatic — only when a material rendered-UI change could gain evidence from a render; silent otherwise; no invocation option | [`rendered-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/rendered-inspection.md) · [`rendered-inspection-environment.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/rendered-inspection-environment.md) · [`design-reference.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/design-reference.md) |
| [[Feature-Code-Hygiene-Review]] | [`code-hygiene.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/code-hygiene.md) | both | conditional and automatic — only when the changed delta adds a tracker-reference comment or a possibly unclear variable name; no invocation option; never changes the Decision | [`code-hygiene.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/code-hygiene.md) |
| [[Feature-Dependency-Tree-Inspection]] | [`dependency-tree-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/dependency-tree-inspection.md) | both (`github-pr-review` API-only mode: supplied output only) | conditional and opt-in — only when dependency review is engaged, the change alters what resolves, and you approve execution or supply the output | [`dependency-tree-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/dependency-tree-inspection.md) |
| [[Feature-Deployment-and-Infrastructure-Review]] | [`deployment-infrastructure-review.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/deployment-infrastructure-review.md) | both (`github-pr-review` API-only: no execution, changed files only) | conditional and automatic — only when the change alters a deployment behavior; no invocation option | [`deployment-infrastructure-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/deployment-infrastructure-deepening.md) |
| [[Feature-Engineering-Design-Review]] | [`engineering-design-review.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/engineering-design-review.md) | both (`github-pr-review` API-only: claims about unchanged files are not checked) | conditional and automatic — only when decision-bearing design content is in the change; no invocation option; adds no verdict or approval state, findings follow the usual severity and Decision rules | [`engineering-design-deepening.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/engineering-design-deepening.md) |
| [[Feature-Review-Execution-Telemetry]] | [`review-execution-telemetry-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/review-telemetry/review-execution-telemetry-model.md) (design record, not a `docs/features/` guide) | design record only — not packaged | not a review option; observational and never decision-affecting | [`review-execution-telemetry-model.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/review-telemetry/review-execution-telemetry-model.md) |

This is the first batch, chosen for maturity, existing canonical
documentation, cross-Skill representativeness, and no prior dedicated
Wiki page. It intentionally excludes `parallel-review.md`,
`fix-prompt.md`, `severity-description.md`, and `reviewer-brief.md` for
now — see the full capability catalog at
[`docs/features/README.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/README.md)
for every optional/advanced capability, documented or not yet
documented here.

## Feature lifecycle rule

A feature gets a new or updated Wiki page when it becomes a meaningful
user-visible capability with stable behavior — not on every PR that
merely touches it. This is a *consideration* alongside the
documentation-impact check in
[`policies/documentation-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/policies/documentation-policy.md),
"Documentation impact for capability changes" — never a mandatory
checklist item or a merge blocker, and irrelevant for internal
refactors or implementation-only changes with no user-visible effect.

## The reusable template

Every feature page follows the same eight sections (headings may be
adjusted slightly to fit a feature's own shape, but the sequence and
intent stay fixed):

1. **What it does** — one-paragraph capability summary.
2. **Why it exists** — the problem or use case it addresses.
3. **When it applies** — trigger, Skill(s), default / conditional /
   requested.
4. **How it works** — the high-level flow only, not the full policy.
5. **Important options / modes** — user-relevant knobs only.
6. **Example** — one realistic, short invocation.
7. **Related features** — links to adjacent feature pages.
8. **Canonical references** — links to the owning
   `shared/policies/*` / Skill `policies/*` file(s) and the matching
   `docs/features/*.md` usage guide.

This template is documented once, here — an individual feature page
does not restate it.

## See also

- [[Home]] — overall Wiki navigation.
- [[Repository-Documentation-Map]] — where every kind of canonical
  content lives, including the boundary this page states for feature
  pages specifically.
- [[Local-Code-Review-Guide]] · [[GitHub-PR-Review-Guide]] — each links
  back to the feature pages relevant to that Skill.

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
| [[Feature-Engineering-Design-Review]] | How a review examines design documents (HLD, ADR, RFC) in a change: proposal versus accepted decision, the evidence a design finding needs, and why missing information is never a finding. |
| [[Feature-Delta-Re-Review]] | How a re-review scopes itself to only what changed since the last pass. |
| [[Feature-GitHub-Publication-and-Authorization]] | What a PR review publishes to GitHub and under what authority. |
| [[Feature-GitHub-Merge-Enforcement]] | When a review's status can be made a required merge check, and why a review never does that on its own. |
| [[Feature-Human-Style-Review-Output]] | The senior-engineer-voice prose summary output option. |
| [[Feature-Human-Reasoning-Checkpoint]] | Why a review may end with questions for you even when it found no defect, and what they are not. |
| [[Feature-Multi-Repository-Review-Target]] | Composing an explicit, caller-named list of local repositories into one combined Review Target. |
| [[Feature-Relationship-Aware-Context]] | How a review follows a change to its callers, implementers, and tests, and discloses what it could not resolve. |
| [[Feature-Rendered-UI-Inspection]] | How a review can look at the actually rendered page for a UI change, what it may ask you, and what it never does. |
| [[Feature-Requirement-Coverage]] | How supplied requirements are checked and reported as covered or not. |
| [[Feature-Runtime-Validation-Evidence]] | How a review can execute commands or reproductions as evidence. |
| [[Severity-and-Decision-Model]] | The P0/P1/P2 severity levels and how the merge decision is derived. |
| [[Packaging-and-Portability]] | How the Skills go from source repository to a standalone archive. |
| [[Development-Workflow]] | Contributor guide for working on this repository itself. |
| [[Benchmark-Testing]] | Orientation to this repository's own review-quality benchmark pipeline. |
| [[Repository-Documentation-Map]] | Where each concern's canonical, authoritative source lives. |
| [[AI-Code-Review-Landscape]] | Neutral snapshot comparing this project against other AI code-review products. |
| [[FAQ]] | Short, practical answers to common questions. |
