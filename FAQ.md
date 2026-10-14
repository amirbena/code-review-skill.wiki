# FAQ

Short, practical answers grounded in what's actually implemented. If an
answer here ever conflicts with a linked canonical file, the file wins —
see [[Repository-Documentation-Map]].

**Does `local-code-review` run automatically, e.g. on every save or
commit?**
No. It must never be invoked automatically. Every invocation — including
every re-review after a fix — requires fresh, explicit user approval
scoped to that one run. See
[`policies/invocation-approval.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/invocation-approval.md).

**Can `local-code-review` post comments to my GitHub PR?**
No. It never touches GitHub, even when you supply an associated PR
reference — that reference is only used to reconcile prior findings as
context. Reading is read-only; there is no publishing path in this
Skill. Use `github-pr-review` for anything GitHub-facing.

**Can `github-pr-review` review and approve my own PR?**
It can review its own PR — analysis always runs and produces a real
verdict. It will **never** submit a formal `Approve` / `Request Changes`
on that work; the result may be published as an informational `COMMENT`
only. See
[`policies/review-authority.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-authority.md).

**If I ask it to "approve if clean," will it approve?**
Only if independently trusted authorization exists, scoped to that exact
PR/HEAD/action, from a source the reviewing agent doesn't control.
Natural-language phrasing like "approve if clean" expresses what you
*want*, not authorization to mutate GitHub — ambiguity always fails
closed to a non-mutating result. See
[[GitHub-PR-Review-Guide]].

**Does either Skill ever merge a PR?**
No. Maximum positive action is **Approve**; neither Skill merges,
deletes branches, or changes approval-count / stale-review branch
protection rules.

**Does either Skill run my tests, linters, or build?**
Linters and builds: not unless a verified isolation boundary exists (or
you explicitly authorize trusted-host execution for that invocation).
Tests: when the review decides to run the repository's **own declared
test command**, it runs on your machine by default, with no sandbox
isolation and clearly-labeled `host` evidence; every safety gate still
applies. Say "run the tests in a sandbox" (or "sandbox only") to make
them sandbox-only for that invocation — they then never fall back to
your machine. Cloning PR code in `github-pr-review`'s repository-backed
mode is still not, by itself, permission to execute anything — see
[`docs/features/runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/runtime-validation.md).

**How can I tell whether runtime validation actually ran, and where?**
Check the report's `Validation` section. Each entry shows `executed`,
`failed`, `skipped`, or `unavailable` with a reason, and every
`executed`/`failed` entry also carries **provenance** — `sandbox`,
`trusted-host`, or `host` — telling you which backend produced it. If you don't see
the section, or every entry is `skipped`/`unavailable`, nothing ran on
any machine. See [[Feature-Runtime-Validation-Evidence]].

**What happens if I give it a Jira ticket it can't reach?**
It stops that Jira-scoped path with an explicit `JIRA CONTEXT
UNRESOLVED` — it never infers the ticket's content from the key, branch
name, or PR title. Supplying no reference at all is fine and never
required. See [[Review-Context-and-Existing-Evidence]].

**Do I need to give it context (a ticket, an ADR) for a review to
work?**
No. Missing optional context never fails or degrades a review — it
proceeds on repository/diff-driven reasoning alone.

**Does "unresolved" mean no caller or consumer exists?**
No. `unresolved` means the review could not establish the relationship
(ambiguous dispatch, unsupported language shape, no usable capability). It
is shown under **Context gaps** and never claims the relationship was
checked. Only `resolved_none` means the search ran and found nothing. See
[[Feature-Relationship-Aware-Context]].

**Does the review build a repository graph or index, or remember
relationships between reviews?**
No. Relationships are looked up per review, only when a trigger raises the
question, with repository search as the baseline. A host may optionally
supply a `relationship-query` capability, consumed as a verifiable claim
with search fallback. There is no graph database, no GraphRAG, no
cross-review memory, and no dedicated local deterministic relationship
index in the delivered architecture.

**Can a P2 finding ever block a clean/approved result?**
No — never, no matter how many P2 findings exist or how strongly worded
one is. Only P0/P1 findings block. See
[[Severity-and-Decision-Model]].

**Is there a maximum number of re-review loops?**
Neither Skill has a loop-count concept — that's an orchestration concern
outside either Skill's package. `local-code-review` ships no
`review-config.yaml` and no `max_loops` setting by design.

**Can I run these Skills outside Claude Code?**
Yes — that's a deliberate design goal. Each Skill is a portable
[Agent Skills](https://agentskills.io/specification) package intended to
run on any compatible runtime (Claude Code, Codex, Cursor, OpenCode).
See [[Packaging-and-Portability]].

**Does it use a specialized reviewer for security, database, or
performance?**
Not a separate persona or a selectable mode. Base review always reasons
about every materially implicated dimension; on top of that, when the
evidence already gathered warrants it, one or more domain-specific
deepening capabilities (Security, Distributed Systems,
Database/Migration, Performance, Dependency/Supply-Chain) engage and
compose into that same single review — never a separate verdict, and
never triggered merely by file type or path. See
[[Specialist-Depth-Review]].

**How is this different from CodeRabbit / Copilot / Bugbot / etc.?**
Those tools mostly compete on bug-finding quality inside a managed SaaS
product. This repository's durable focus is the **governance
protocol** — who may review, what exact state was reviewed, whether
review authority is valid, and how the final decision is produced — as a
portable, self-contained fallback that needs no external review service.
See [[AI-Code-Review-Landscape]] and
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md).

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
