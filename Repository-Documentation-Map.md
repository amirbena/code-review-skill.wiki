# Repository Documentation Map

**This Wiki is explanatory and navigational material, never an
authoritative contract.** Every normative rule has one canonical home in
the repository. This page answers: *"I want to know or change X — where is
the canonical source?"*

## Ownership at a glance

| Concern | Canonical home |
|---|---|
| What a Skill does: identity, inputs, procedure, boundaries | that Skill's `SKILL.md` under [`skills/`](https://github.com/amirbena/code-review-skill/tree/release/v3/skills) |
| Severity, evidence, the finding shape, the decision, `REVIEW INCOMPLETE` | [`skills/review-core/rules/findings.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-core/rules/findings.md) |
| Read-only posture, untrusted content, Git safety | [`skills/review-core/rules/safety.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-core/rules/safety.md) |
| Publishing rules | [`skills/review-publish-github/`](https://github.com/amirbena/code-review-skill/tree/release/v3/skills/review-publish-github) |
| Code execution rules | [`skills/review-runtime-check/`](https://github.com/amirbena/code-review-skill/tree/release/v3/skills/review-runtime-check) |
| Why v3 is shaped this way: Core/mini-skill boundaries, safety guarantees S1–S10, versioning, compatibility names | [v3 ADR](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/v3-architecture/adr-v3-review-core.md) |
| Module map and rule ownership | [`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/ARCHITECTURE.md) |
| Moving from v2; what was removed | [`docs/migration-v2-to-v3.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/migration-v2-to-v3.md) |
| Short per-Skill pages | [`docs/features/`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/features/README.md) |
| Installing and updating, with verification evidence | [`docs/distribution.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/distribution.md) |
| Releases, CHANGELOG, versioning | [`docs/RELEASE.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/RELEASE.md), [`policies/release-changelog-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/release-changelog-policy.md) |
| Repository-development rules (branches, commits, PRs, docs style, packaging) | [`AGENTS.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/AGENTS.md) and [`policies/`](https://github.com/amirbena/code-review-skill/tree/release/v3/policies) |
| Contribution ownership and claiming | [`CONTRIBUTING.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/CONTRIBUTING.md), [`policies/contribution-ownership-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/contribution-ownership-policy.md) |
| Benchmark corpus, contracts and metrics | [`benchmark/`](https://github.com/amirbena/code-review-skill/tree/release/v3/benchmark), [`runtime_platform/benchmark/`](https://github.com/amirbena/code-review-skill/tree/release/v3/runtime_platform/benchmark) |
| Test suite structure | [`tests/README.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/tests/README.md) |
| Reporting a vulnerability | [`SECURITY.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/SECURITY.md) |

## Common questions

- **Change what counts as P0 or P1?** `skills/review-core/rules/findings.md`
  (maintainer-led: a semantic contract).
- **Add behavior to a mini-skill?** Its own `SKILL.md` and files. A
  mini-skill never redefines the Core's rules; see
  [`policies/skill-development-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/skill-development-policy.md).
- **Find the packaging manifest?**
  [`scripts/packaging/package-manifest.json`](https://github.com/amirbena/code-review-skill/blob/release/v3/scripts/packaging/package-manifest.json).
- **Understand a benchmark fixture or metric?** [[Benchmark-Testing]].
- **Document a repository-development change?**
  [`policies/documentation-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/documentation-policy.md).

## What this Wiki is for

Orientation and cross-linking, not a second specification. Expect short
explanations plus links. If a page here disagrees with the file it links
to, that is a Wiki bug and the file wins. Start at [[Home]].
