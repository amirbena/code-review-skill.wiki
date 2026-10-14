# code-review-skill Wiki

**code-review-skill** provides two portable **Code Review Agent Skills**
that share one review standard: one for local, not-yet-PR'd changes, one
for an existing GitHub Pull Request. Each Skill is packaged as a
standalone [Agent Skills](https://agentskills.io/specification) archive
and runs on any compatible runtime (Claude Code, Codex, Cursor, OpenCode,
…) — see the repository
[README](https://github.com/amirbena/code-review-skill/blob/main/README.md).

This Wiki is **explanatory and navigational only**. It summarizes and
links to the canonical repository files; it never defines review
behavior itself. Where anything here appears to disagree with a file in
the repository, the repository file wins — see
[[Repository-Documentation-Map]].

## Who this is for

- **Engineers** who want to review their own local changes before
  opening a PR, or review someone else's open PR.
- **Contributors** who want to understand the repository's own
  development rules before opening a pull request against it.
- **Evaluators** comparing this project's governance model against other
  AI code-review products.

## The two Skills, in one sentence each

| Skill | Reviews | Delivers |
|---|---|---|
| [`local-code-review`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/SKILL.md) | your local Git delta — committed, staged, unstaged, untracked | one structured report back to the caller |
| [`github-pr-review`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/SKILL.md) | an existing GitHub Pull Request | a report (passive), or inline comments + an Approve/Request Changes decision (active) |

Not sure which one you need? See [[Choosing-a-Review-Skill]].

## Where to start

- New to the project → [[Getting-Started]]
- Want the mental model before diving into policy files → [[How-the-Review-Model-Works]] and [[Architecture-Overview]] (the entry point to the architecture pages)
- Want to know when a review goes deeper than its base pass → [[Specialist-Depth-Review]]
- Using `local-code-review` → [[Local-Code-Review-Guide]]
- Using `github-pr-review` → [[GitHub-PR-Review-Guide]]
- Want a per-feature at-a-glance page (runtime validation, requirement
  coverage, delta re-review, GitHub publication, human-style output, …) →
  [[Feature-Pages]]
- Understanding how a review follows a change to its callers, implementers,
  and tests — and how it discloses what it could not resolve →
  [[Feature-Relationship-Aware-Context]]
- Contributing to *this* repository → [[Development-Workflow]]
- Understanding this repository's own review-quality benchmark and its
  PR-time selection/gating pipeline → [[Benchmark-Testing]]
- Understanding what a review records about itself, and how that differs from
  benchmark ground truth → [[Feature-Review-Execution-Telemetry]]
- "Where's the canonical source for X?" → [[Repository-Documentation-Map]]
- Comparing against CodeRabbit, Qodo, Greptile, Copilot, Cursor, Amazon Q → [[AI-Code-Review-Landscape]]
- Quick answers → [[FAQ]]

## Where canonical rules actually live

This Wiki never redefines behavior. The repository owns all normative
content:

- **Repository-development rules** (branching, PRs, merges, docs style):
  [`AGENTS.md`](https://github.com/amirbena/code-review-skill/blob/main/AGENTS.md)
  and [`policies/`](https://github.com/amirbena/code-review-skill/tree/main/policies)
- **Shared review semantics** (scope, severity, evidence, context):
  [`shared/policies/`](https://github.com/amirbena/code-review-skill/tree/main/shared/policies)
- **Per-Skill behavior**: each Skill's own `SKILL.md`,
  [`skills/local-code-review/`](https://github.com/amirbena/code-review-skill/tree/main/skills/local-code-review),
  [`skills/github-pr-review/`](https://github.com/amirbena/code-review-skill/tree/main/skills/github-pr-review)
- **Architecture**: [`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md)

Full ownership map: [[Repository-Documentation-Map]].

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
| [[Feature-Review-Execution-Telemetry]] | What a review records about what it inspected, and why that is not benchmark ground truth. |
| [[Feature-Runtime-Validation-Evidence]] | How a review can execute commands or reproductions as evidence. |
| [[Severity-and-Decision-Model]] | The P0/P1/P2 severity levels and how the merge decision is derived. |
| [[Packaging-and-Portability]] | How the Skills go from source repository to a standalone archive. |
| [[Development-Workflow]] | Contributor guide for working on this repository itself. |
| [[Benchmark-Testing]] | Orientation to this repository's own review-quality benchmark pipeline. |
| [[Repository-Documentation-Map]] | Where each concern's canonical, authoritative source lives. |
| [[AI-Code-Review-Landscape]] | Neutral snapshot comparing this project against other AI code-review products. |
| [[FAQ]] | Short, practical answers to common questions. |
