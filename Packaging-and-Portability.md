# Packaging and Portability

How the two Skills go from source repository to a standalone, portable
archive. Canonical:
[`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md) §7
and §10,
[`policies/skill-development-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/policies/skill-development-policy.md).

## Source layout vs. distribution layout

```text
source repository layout            standalone Skill archive
(skills/<name>/, shared/)                (dist/*.zip)
    ↓                                        ↓
skills/<name>/SKILL.md              →   SKILL.md            (archive root)
skills/<name>/runbooks/…            →   runbooks/…
skills/<name>/templates/…           →   templates/…
skills/<name>/policies/…            →   policies/…
skills/<name>/metadata/…            →   metadata/…
shared/policies/…, shared/templates/…  →  shared/policies/…, shared/templates/…
```

[`scripts/packaging/package-manifest.json`](https://github.com/amirbena/code-review-skill/blob/main/scripts/packaging/package-manifest.json)
is the single source of truth for archive contents. `SKILL.md` moves from
source depth 2 to archive depth 0, so packaging applies a narrow,
deterministic link-rewrite across the staged Markdown (`../../shared/...`
→ `shared/...`, and similarly for nested files) — Skill-internal links are
untouched, and the canonical source files remain the single source of
truth.

## Building an archive (manual / offline)

```bash
./scripts/package-skills.sh local    # -> dist/local-code-review-skill.zip
./scripts/package-skills.sh github   # -> dist/github-pr-review-skill.zip
./scripts/package-skills.sh all      # both
```

PowerShell: `./scripts/package-skills.ps1 <local|github|all>`. Needs the
`zip`/`unzip` command-line tools on macOS/Linux, or PowerShell on
Windows. Archives land under the ignored `dist/` directory.

## Distribution model

```text
source repository
       ↓
canonical deterministic build
       ↓
amirbena/code-review-skills
       ↓
skills.sh / Claude / Codex / Cursor / Copilot
```

- **What is distributed:** the two Skills, `local-code-review` and
  `github-pr-review`, as deterministic, self-contained Skill trees.
- **Where from:** `amirbena/code-review-skill` stays the canonical
  development repository. Each release builds the trees and publishes them
  to the generated `amirbena/code-review-skills` repository, which nobody
  edits by hand. That repository is the normal consumer-facing install
  surface.
- **Vendor metadata:** plugin/marketplace files wrap the same canonical
  trees. There are no vendor-specific copies of the Skills.

## Recommended installation

Install from the distribution repository through your tool's own mechanism.
The portable path is:

```bash
npx skills add amirbena/code-review-skills --skill <name>
```

Claude Code, Codex, Cursor, and GitHub Copilot consume the same published
distribution through their supported plugin/Skill mechanisms. Exact
commands and per-tool update instructions live in
[`docs/distribution.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/distribution.md),
which is the authoritative guide.

## Verification status (v1.56.0, 2026-09-24)

Evidence is recorded in
[#511](https://github.com/amirbena/code-review-skill/issues/511).

| Consumer | Status |
|---|---|
| skills CLI / skills.sh | installation verified; cross-release update still pending |
| Claude Code | installation and discovery verified; runtime smoke of both Skills verified |
| Codex | installation and discovery verified; runtime smoke of both Skills verified |
| Cursor | installation and discovery verified; runtime invocation verified |
| GitHub Copilot | installation exercised; no runtime smoke recorded |

Windows verification is still pending, and no per-tool update path is
verified yet.

"Runtime verified" means the Skill was discovered, loaded, and invoked
successfully and respected its basic invocation and input contract. It does
not mean review-quality correctness was established by that smoke test;
review quality is covered by the repository's deterministic tests and
benchmark (see [[Benchmark-Testing]]).

## Manual / offline installation (fallback)

Release ZIPs on GitHub Releases remain valid archival and manual
distribution artifacts, useful offline or where managed installation is
unavailable. A direct ZIP install is not equivalent to managed
distribution: it sends no skills.sh install telemetry, so it does not
contribute to skills.sh listing or discovery, and it has no update command.

## What's never packaged

Repository-development files — `AGENTS.md`, this repository's
`policies/`, everything under `docs/` (including `ARCHITECTURE.md` and
`features/`), and the root `README.md` — are **never** packaged, and **no
packaged Skill resource may depend on them**. A distributed archive must
remain fully correct and self-explanatory with those files deleted from
the consumer's environment entirely. See
[`policies/skill-development-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/policies/skill-development-policy.md),
"Packaged Skills Are Independent of Repository-Level Development
Instructions."

## Runtime portability

The canonical Skill (`SKILL.md` plus its packaged policies, runbooks,
templates, and shared resources) must remain usable on **any**
Agent Skills-compatible runtime — Claude Code, Codex, Cursor, OpenCode,
or another. External dependencies are expressed as capabilities (e.g.
"authenticated GitHub access with sufficient review permissions"), never
as a required vendor-specific tool name.

A runtime adapter (e.g. an optional `agents/openai.yaml` file) may
improve discovery, presentation, or configuration for one consumer, but
must never redefine review scope, severity, mutation boundaries, output
contracts, or dependency requirements. Ignoring or removing an adapter
still leaves a coherent Skill.

| Concern | Claude | Codex | Cursor | OpenCode |
|---|---|---|---|---|
| Canonical directory-based `SKILL.md` | documented | documented/static validation | documented | documented |
| Runtime-specific adapter required | no | no | no | no |
| Optional adapter used here | none | `agents/openai.yaml` | none | none |

Full compatibility table:
[`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md) §10.

## Validating a package

```bash
python3 scripts/validate-skill-metadata.py skills/local-code-review --containment-root .
python3 scripts/validate-skill-metadata.py skills/github-pr-review --containment-root .
```

Packaging-boundary guard tests live under
[`tests/integration/packaging/`](https://github.com/amirbena/code-review-skill/tree/main/tests/integration/packaging) —
see [[Development-Workflow]].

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
