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

[`scripts/package-manifest.json`](https://github.com/amirbena/code-review-skill/blob/main/scripts/package-manifest.json)
is the single source of truth for archive contents. `SKILL.md` moves from
source depth 2 to archive depth 0, so packaging applies a narrow,
deterministic link-rewrite across the staged Markdown (`../../shared/...`
→ `shared/...`, and similarly for nested files) — Skill-internal links are
untouched, and the canonical source files remain the single source of
truth.

## Building an archive

```bash
./scripts/package-skills.sh local    # -> dist/local-code-review-skill.zip
./scripts/package-skills.sh github   # -> dist/github-pr-review-skill.zip
./scripts/package-skills.sh all      # both
```

PowerShell: `./scripts/package-skills.ps1 <local|github|all>`. Needs the
`zip`/`unzip` command-line tools on macOS/Linux, or PowerShell on
Windows. Archives land under the ignored `dist/` directory.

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
