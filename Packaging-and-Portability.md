# Packaging and Portability

How the two Skills go from source repository to a standalone, portable
archive. Canonical:
[`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/ARCHITECTURE.md) §7
and §10,
[`policies/skill-development-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/policies/skill-development-policy.md).

## Source layout vs. distribution layout

```text
source repository layout            standalone Skill archive
(skills/<name>/, shared/)                (dist/skills/<name>/, dist/*.zip)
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
./scripts/packaging/package-skills.sh local    # -> dist/local-code-review-skill.zip
./scripts/packaging/package-skills.sh github   # -> dist/github-pr-review-skill.zip
./scripts/packaging/package-skills.sh all      # both
```

PowerShell: `./scripts/packaging/package-skills.ps1 <local|github|all>`. Needs the
`zip`/`unzip` command-line tools on macOS/Linux, or PowerShell on
Windows. Everything lands under the git-ignored `dist/` directory: the
build first produces a deterministic, self-contained Skill tree per Skill at
`dist/skills/<name>/` plus a content manifest at `dist/skills-manifest.json`
(per-file SHA-256 and an aggregate tree hash), then builds each zip from
exactly that tree. Rebuilding the same commit reproduces the same manifest.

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

## Which install paths are verified

Which consumers have been exercised end to end — installation, discovery of
both Skills, a runtime smoke run, and the update path — changes with each
tool and release, so it is recorded in one place only: the compatibility
section of
[`docs/distribution.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/distribution.md).
That page distinguishes **verified** (a real run against the published
distribution repository) from **documented** (the tool's own documentation
says it should work) and never treats an unrecorded cell as working.

A successful runtime smoke only shows that a Skill can be discovered,
loaded, and invoked, and that it follows its basic input contract. It does
not show that review output is correct; review quality is covered by the
repository's deterministic tests and benchmark (see
[[Reliability-and-Benchmarks]]).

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
python3 scripts/validation/validate-skill-metadata.py skills/local-code-review --containment-root .
python3 scripts/validation/validate-skill-metadata.py skills/github-pr-review --containment-root .
```

CI additionally builds both Skill trees and validates each against the Agent
Skills specification (`skills-ref`). Packaging-boundary guard tests live under
[`tests/integration/packaging/`](https://github.com/amirbena/code-review-skill/tree/main/tests/integration/packaging) —
see [[Development-Workflow]].
