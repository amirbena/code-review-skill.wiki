# Getting Started

Practical first steps to use either Skill. For the "which one do I want"
question, see [[Choosing-a-Review-Skill]] first if you're unsure.

## 1. Package the Skill you need

Both Skills live in one repository but are packaged as separate,
standalone archives. From the repository root:

```bash
./scripts/package-skills.sh local    # -> dist/local-code-review-skill.zip
./scripts/package-skills.sh github   # -> dist/github-pr-review-skill.zip
./scripts/package-skills.sh all      # both
```

PowerShell: `./scripts/package-skills.ps1 <local|github|all>`. See
[[Packaging-and-Portability]] for what actually goes into an archive.

## 2. Install it into your runtime

Unzip the archive directly into your runtime's Skill directory — each
archive already keeps `SKILL.md` at its own root:

- Claude Code: `.claude/skills/<name>/`
- generic Agent Skills runtimes: `.agents/skills/<name>/`
- Cursor: `.cursor/skills/<name>/`
- OpenCode: `.opencode/skills/<name>/`

## 3. Invoke it in plain language

Neither Skill needs a special command syntax.

**`local-code-review`** — opt-in, every single time (see
[[Local-Code-Review-Guide]]):

```text
review my local changes before I push
```

**`github-pr-review`** — takes a PR URL or number (see
[[GitHub-PR-Review-Guide]]):

```text
review PR https://github.com/acme/app/pull/812
```

Missing optional context (a ticket, an ADR, a PR reference) never fails
or degrades either review — see
[[Review-Context-and-Existing-Evidence]].

If you asked either Skill to run the repository's own tests/lint as
evidence, check the report's `Validation` section to see whether it
actually ran and on which backend (`sandbox`, `trusted-host`, or `host`)
— repository tests run on your machine by default — see
[[Feature-Runtime-Validation-Evidence]].

## Where to go next

- Full per-Skill onboarding: each Skill's own README —
  [`skills/local-code-review/README.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/README.md),
  [`skills/github-pr-review/README.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/README.md)
- Optional/advanced capabilities (review context, runtime validation,
  parallel review, human-style output, delta re-review, fix prompts):
  [`docs/features/`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/README.md)
- Contributing to the repository itself: [[Development-Workflow]]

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
