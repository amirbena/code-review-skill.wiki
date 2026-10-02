# GitHub PR Review Architecture

This page shows how `github-pr-review` is built: how a review of a Pull
Request flows from invocation to an optional publication, and what makes this
mode different. For how to *use* it, see [[GitHub-PR-Review-Guide]]. Back to
[[Architecture-Overview]].

`github-pr-review` is an **adapter** over the [[Shared-Review-Engine]]. It
acquires a PR as the Review Target and hands it to the engine, as the local
adapter does. It then adds a layer the local adapter does not need: deciding
whether, and under whose authority, anything may be written back to GitHub.

## The flow

```mermaid
sequenceDiagram
    actor U as Caller
    participant S as github-pr-review
    participant GH as GitHub
    participant E as Shared engine
    participant A as Authorization gate

    U->>S: PR + requested mode (default PASSIVE)
    S->>GH: identity, authority, PR metadata
    S->>GH: reviewed SHA (HEAD) + full paginated PR scope
    opt repository-backed checkout requested
        S->>GH: isolated, read-only checkout at the reviewed SHA
    end
    S->>E: Review Target + context + prior-review evidence
    E-->>S: findings + Decision
    S-->>U: Reviewer Brief (private)
    S->>GH: confirm HEAD has not moved
    S->>A: mode, independence, permission, current HEAD
    alt authorized and HEAD unchanged
        A->>GH: publish review (and optional status)
    else not authorized, preview-only, or stale
        A-->>U: report only, with the reason
    end
```

## What is specific to GitHub mode

**Reviewed-SHA binding and stale-HEAD protection.** The review is tied to the
exact commit (HEAD) that was reviewed. HEAD is re-checked before anything is
submitted; if the PR moved, nothing is published and the review is treated as
stale, so a verdict is never attached to code it did not examine.

**Review authority.** The Skill resolves who is reviewing and whether they
may act. Self-review is allowed — the analysis runs in full — but a formal
approval on one's own work is withheld.

**PASSIVE / SEMI / ACTIVE.** Publication is a separate decision from
analysis:

| Mode | Behavior |
|---|---|
| `PASSIVE` (default) | Return a report; write nothing to GitHub |
| `SEMI` | Show what *would* be published; write nothing |
| `ACTIVE` | Publish, if authority, independence, permission, and HEAD all check out |

An unclear request fails closed to not publishing. A verdict is not itself a
GitHub event, and approving a PR is not authority to merge. See
[[Feature-GitHub-Publication-and-Authorization]].

**Prior-review evidence.** Earlier reviews and comments on the PR are
classified (still relevant, resolved, stale, duplicate, settled, speculative)
and used as evidence. When prior reviewed state exists, a re-review can be
limited to what changed since. See [[Feature-Delta-Re-Review]]. A PR whose
base is another open PR is treated as one layer of a stack, scoped to its own
changes.

**Optional checkout.** The Skill can materialize an isolated, read-only
checkout at the reviewed SHA for deeper context. It is context only: no code
from the PR is executed, and the checkout is removed on every exit path. If
it fails, an optional checkout degrades visibly to API-only; a required one
yields `REVIEW INCOMPLETE`.

**Parallel workers (optional).** Independent review dimensions may run as
read-only workers over the same snapshot. They return candidate findings
only; one aggregator reconciles them and derives the single decision.

**Reviewer Brief.** A private summary for the human caller, composed *after*
the findings and decision are final. It is never an input to the GitHub
review, so it cannot reach GitHub.

**Publication boundary.** The GitHub review body and inline comments are built
only from their own templates, then pass through the authorization gate. An
optional machine-readable status can be published for the exact reviewed SHA.
See [[Feature-GitHub-Merge-Enforcement]].

## Where it joins the shared engine

The Review Target, context, and prior evidence enter the same engine as in
local mode, and the same severity, coverage, and mechanical decision come out.
Only the labels differ: `Approve` / `Request Changes` here, versus
`REVIEW CLEAN` / `CHANGES REQUIRED` locally. An incomplete review is
`REVIEW INCOMPLETE` in both.

## Canonical references

- Skill entry: [`skills/github-pr-review/SKILL.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/SKILL.md)
- Flow: [`active-pr-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/runbooks/active-pr-review.md) and [`passive-pr-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/runbooks/passive-pr-review.md)
- Authorization: [`review-action-authorization.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-action-authorization.md)
- Reviewer Brief: [`reviewer-brief.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/reviewer-brief.md)
- GitHub-only policies: [`skills/github-pr-review/policies/`](https://github.com/amirbena/code-review-skill/tree/main/skills/github-pr-review/policies)

See also [[Local-Code-Review-Architecture]] for the other adapter.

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
