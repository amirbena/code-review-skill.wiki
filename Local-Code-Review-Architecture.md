# Local Code Review Architecture

This page shows how `local-code-review` is built: how a review of local Git
changes flows from invocation to a returned report, and what is specific to
this mode. For how to *use* it, see [[Local-Code-Review-Guide]]. Back to
[[Architecture-Overview]].

`local-code-review` is an **adapter** over the [[Shared-Review-Engine]]. It
acquires a local Git change as the Review Target, hands it to the engine, and
returns what the engine produces as a report.

## The flow

```mermaid
sequenceDiagram
    actor U as Caller
    participant L as local-code-review
    participant G as Local Git
    participant E as Shared engine

    U->>L: explicit approval for this run
    L->>G: read-only inspection of the four state categories
    G-->>L: committed / staged / unstaged / untracked changes
    L->>L: Review Target + staged fingerprint
    opt context or PR reference supplied
        L->>L: resolve context, read prior evidence
    end
    L->>E: Review Target + context
    E-->>L: findings + Decision
    L-->>U: report (nothing written, nothing published)
```

## What is specific to local mode

**Explicit invocation.** The Skill never runs on its own. Every run —
including a re-review after fixes — needs fresh, explicit approval from the
user for that run. Approval from an earlier run does not carry over. Owner:
[`invocation-approval.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/invocation-approval.md).

**Four state categories.** Local work exists in several states, and the Skill
inspects each separately rather than blending them:

| Category | Meaning |
|---|---|
| committed | commits on the branch relative to a base |
| staged | changes added to the index |
| unstaged | tracked changes not yet staged |
| untracked | new files Git does not yet track |

The report attributes each finding to its category. Owner:
[`repository-state.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/repository-state.md).

**Staged fingerprint.** A fingerprint of the staged changes is computed so a
later re-review can tell whether the staged content changed.

**Optional context.** A caller may supply requirements, a Jira key or
GitHub Issue, a design note, or a reference to an associated PR. These focus
the review and let it reason about intended scope. They never widen the
Review Target; the local changes remain the only thing reviewed. A Jira key
that cannot be resolved stops the review as `JIRA CONTEXT UNRESOLVED` rather
than being guessed at. A PR reference supplies *prior review evidence*, not
a new target.

**Optional multi-repository target.** A caller may name two or more local
repositories to be reviewed as one combined target. Omitted, behavior is
unchanged. See [[Feature-Multi-Repository-Review-Target]].

**Read-only, no GitHub mutation.** The Skill does not edit files, commit,
push, or change anything on GitHub. It also does not keep state between
invocations. A command may be run as validation evidence only under the
narrow rules in [[Feature-Runtime-Validation-Evidence]].

**What it does not have.** No temporary checkout, no parallel workers, no
inline comments or approval events — those belong to the GitHub adapter.

## Where it joins the shared engine

After the Review Target and context are established, local review is the
shared engine: the same depth classification, reasoning, severity, coverage,
and mechanical decision. The decision is shown as `REVIEW CLEAN`,
`CHANGES REQUIRED`, or `REVIEW INCOMPLETE`.

## Canonical references

- Skill entry: [`skills/local-code-review/SKILL.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/SKILL.md)
- Flow: [`runbooks/local-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/runbooks/local-review.md)
- Local-only policies:
  [`skills/local-code-review/policies/`](https://github.com/amirbena/code-review-skill/tree/main/skills/local-code-review/policies)

See also [[GitHub-PR-Review-Architecture]] for the other adapter.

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
