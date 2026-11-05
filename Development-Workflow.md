# Development Workflow

A contributor-oriented navigation page for working on **this
repository** — not on either Skill's review behavior as a user. Every
rule here is owned by
[`AGENTS.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/AGENTS.md),
[`policies/`](https://github.com/amirbena/code-review-skill/tree/release/v3/policies),
and [`CONTRIBUTING.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/CONTRIBUTING.md) —
this page links out rather than restating them.

> **v3 branch flow.** v3 work flows `feature → release/v3 → main`. Open
> v3 PRs against `release/v3`; only the cutover PR merges `release/v3` into
> `main` (see
> [`docs/RELEASE.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/RELEASE.md)).

## Start here

Development of this repository has one canonical entrypoint:
[`AGENTS.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/AGENTS.md).
It states the global invariants (dedicated task branches, read-only Git
safety, clean task exit, one canonical home per rule) and routes each
task to the one focused policy under
[`policies/`](https://github.com/amirbena/code-review-skill/tree/release/v3/policies)
that owns its detail.

## Contribution paths

[`CONTRIBUTING.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/CONTRIBUTING.md)
defines three ownership classes, applied via GitHub Issue labels:

| Label | For |
|---|---|
| `good first issue` | A bounded task with an already-well-defined expected behavior — fixtures, docs, bounded tests, isolated tooling |
| `contributor-owned` | A whole capability whose boundaries/invariants/acceptance-criteria are defined but implementation approach is open |
| `maintainer-led` | Semantic/architectural contracts — finding identity, severity, decision derivation, evidence thresholds, cross-Skill contracts |

Full model:
[`policies/contribution-ownership-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/contribution-ownership-policy.md).

## Claiming and branching

1. Comment `/claim` on an open, unclaimed issue with a contribution-ready
   label.
2. Fork, then create a branch named `<type>/<short-description>` —
   `feat/`, `fix/`, `docs/`, `test/`, `refactor/`, `chore/`, `research/`.
3. Implement the issue without unrelated changes.

Full claim mechanics (bot behavior, churn protection, `/unclaim`):
[`CONTRIBUTING.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/CONTRIBUTING.md).

## Validation before opening a PR

Local validation is targeted: run the checks relevant to what you changed.
The repository's
[README](https://github.com/amirbena/code-review-skill/blob/release/v3/README.md)
maps each kind of change to its checks, and CI
([`validate.yml`](https://github.com/amirbena/code-review-skill/blob/release/v3/.github/workflows/validate.yml),
pull requests only) routes each PR to a full, reduced, or documentation-only
test tier and remains the authoritative gate before merge. After one-time
setup, from the repository root, the full set CI can run is:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python3 scripts/validation/validate-skill-metadata.py skills/<name> --containment-root .
python3 scripts/validation/validate-markdown-links.py
python3 -m unittest discover -s tests -t .
./scripts/packaging/package-skills.sh all
```

Run one test module with, e.g.
`python3 -m unittest tests.unit.package_domain.test_version`. Test suite
layout is documented in [`tests/README.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/tests/README.md).

## CHANGELOG and release intent

**Never edit `CHANGELOG.md` directly.** A release-worthy change (it
touches shipped Skill content under `skills/`, or the
packaging/distribution scripts) declares its intent as two lines in the
pull request description — `Release category:` and `Release entry:` —
checked by a deterministic classifier before merge. Everything else
declares `Release category: none`. Full convention:
[`docs/RELEASE.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/RELEASE.md),
[`policies/release-changelog-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/release-changelog-policy.md).

## PR and merge

Opening a PR applies
[`.github/PULL_REQUEST_TEMPLATE.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/.github/PULL_REQUEST_TEMPLATE.md)
automatically. `main` is protected; every PR must satisfy repository
checks and review before an authorized maintainer merges it — claiming
an issue never bypasses that. Full merge/Git rules:
[`policies/git-pr-merge-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/git-pr-merge-policy.md).

## Documentation and Skill-development rules

- Documentation structure and layering (README vs. `docs/` vs. policy):
  [`policies/documentation-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/documentation-policy.md)
- Skill packaging, runbook design, portability:
  [`policies/skill-development-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/skill-development-policy.md)
- Repository-owned Python style:
  [`policies/python_scripts_coding_policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/python_scripts_coding_policy.md)
- Review orchestration boundaries (implementer/reviewer separation):
  [`policies/review-orchestration-policy.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/policies/review-orchestration-policy.md)

## "Where do I put a new rule?"

See [[Repository-Documentation-Map]] for the full ownership breakdown —
it answers exactly this question for any kind of change.
