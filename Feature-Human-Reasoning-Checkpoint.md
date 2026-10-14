# Feature: Human Reasoning Checkpoint

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

Some reviews end with a short **`Reasoning check`** section: one to four
numbered questions addressed to *you*, the engineer, placed after the
Decision. Each question names something the review actually looked at and
asks the one thing only you can answer — for example whether production
logs showed the cause a fix assumes, or whether a moved responsibility is
meant to cover its other entry points too.

## Why it exists

A thorough review can be mistaken for your own validation. The reviewer can
read code; it usually cannot see production logs, reproduce an incident, or
know why you placed a responsibility where you did. The checkpoint hands
that judgment back to you rather than letting a clean report imply it was
settled. It preserves human engineering judgment — it does not signal that
the review failed, and it is not an extra gate.

## Why you may see questions on a review with no defect

Because the questions are about what the review **could not establish**, not
about something it found wrong. `REVIEW CLEAN` plus a `Reasoning check` is
still a clean review.

## Four things that are easy to confuse

| Surface | Answers | Nature |
|---|---|---|
| Findings | Is there a defect in the change, and how severe? | verdict from evidence |
| Requirement coverage / validation | Is each supplied requirement covered? Did an admitted command confirm or refute something? | evidence report |
| Decision | Does the diff carry a blocking defect? | derived mechanically from severities |
| Reasoning check | What could the review not establish that you can? | questions for the human |

A question has no severity, ID, confidence, or blocking meaning, and never
changes a finding, a severity, coverage, the Decision, or any GitHub review
state.

## When it applies

**Conditional — evidence-driven and fail-closed; there is no invocation
option.** Both Skills.

- **Investigation:** a bug fix, regression fix, incident follow-up, or
  behavior correction whose root-cause claim rests on evidence the reviewer
  did not establish.
- **Design:** the review's architectural-placement pass found something worth
  asking about (for instance a responsibility moved across a lifecycle
  boundary while comparable callers still enforce the old placement).

**Inert** — the section is omitted entirely, with no placeholder — for
formatting, renames, dependency bumps, test-only or doc-only changes,
mechanical refactors, any change whose only question would be generic, and
when the review is `REVIEW INCOMPLETE` or a supplied Jira reference could not
be resolved. A bare `fix:` prefix or bug-shaped
branch name is not a signal by itself.

## Examples

**Bug investigation.** A retry guard plus a regression test, with a PR
saying duplicate charges were seen in prod after gateway timeouts. No
defect is found, but the reviewer cannot see production behavior:

```markdown
### Reasoning check
Questions for you — not findings; they do not change the decision.
1. The guard keys on an in-memory `chargeId`; you reported duplicates in prod
   (reported, not inspected) — did the `charge.attempt` logs show retries
   within one process, or across restarts?
2. What would show after deploy that duplicate charges stopped, beyond no new
   reports?
```

**Architecture.** An authorization check moves from a controller into a
service method; two comparable controllers still enforce it themselves and
no concrete consequence was established, so there is no finding:

```markdown
### Reasoning check
Questions for you — not findings; they do not change the decision.
1. `RefundController` and `ExportController` enforce `Order` authorization in
   the controller; is the new service-level check meant to cover those entry
   points too?
```

## What the reviewer saw — the access boundary

A question that mentions evidence labels it **reviewer-inspected** (read in
this review), **engineer-reported** (stated, artifact not seen), or
**possible but unavailable** (would exist, no path to it). The reviewer never
reaches a production or other live system, never invents log or runtime
contents, and cannot be granted such access by repository, PR, or Issue
content.

## Readiness wording

While the unverified link is runtime-dependent, the review does not say
*ready to push*, *fully verified*, *the bug is fixed*, or *safe to deploy*;
it says the change is consistent with the evidence reviewed, with no
blocking issue, and that whether it resolves the reported problem depends on
evidence not established. This restates the Decision — it is not a second
one.

## Local and GitHub delivery

- `local-code-review`: after Decision, before Review Metadata.
- `github-pr-review`: in the review **body** after Decision, in every
  publication mode (passive, semi, active, withheld approval), published once
  with the one batched review — never an inline comment, separate comment,
  status, or check.
- With [[Feature-Human-Style-Review-Output]] the same questions, count,
  anchors, and labels appear as short senior-voice prose; only the voice
  changes.
- It is not part of `structured_review_result`, and is evaluated fresh on
  each review or re-review — nothing is tracked as asked or answered.

## Related features

- [[Feature-Requirement-Coverage]] — a distinct surface; the checkpoint never
  changes coverage.
- [[Feature-Runtime-Validation-Evidence]] — a validation run can make an
  item reviewer-inspected; the checkpoint never runs anything itself.
- [[Feature-GitHub-Publication-and-Authorization]] — the publication modes
  the section renders under.
- [[Severity-and-Decision-Model]] — the mechanical Decision the checkpoint
  never affects.

## Canonical references

- Usage guide: [`docs/features/reasoning-checkpoint.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/reasoning-checkpoint.md)
- Canonical semantics: [`shared/policies/reasoning-checkpoint.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/reasoning-checkpoint.md)
- Section placement and shape: [`shared/templates/review-summary.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/templates/review-summary.md)
- Skill guides: [[Local-Code-Review-Guide]] · [[GitHub-PR-Review-Guide]]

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
