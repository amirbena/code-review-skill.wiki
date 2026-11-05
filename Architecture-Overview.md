# Architecture Overview

v3 is one small read-only **Review Core** plus independently selectable
**mini-skills**. The repository's map is
[`docs/ARCHITECTURE.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/ARCHITECTURE.md);
the decision record, with reasons and the removed v2 mechanisms, is the
[v3 ADR](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/v3-architecture/adr-v3-review-core.md).

```text
your natural-language request
        │
        ▼
review-core   resolve target → read → review → decide (read-only)
        │
        ├── nothing extra asked ──► Core report (+ JSON on request)
        └── mini-skills selected ─► each adds findings or delivery
```

## Pieces

| Kind | Skills |
|---|---|
| Core | `review-core`: the review, the report, the JSON result |
| Delivery | `review-publish-github` |
| Depth | `review-requirements`, `review-deep-investigation`, `review-suggestions` |
| Domain | `review-security`, `review-backend`, `review-frontend` |
| Execution | `review-runtime-check` |
| Compatibility | `local-code-review`, `github-pr-review`: thin wrappers over `review-core` |

## Design rules

- **The Core is read in full on every run.** There is no conditional
  loading, loading inventory, router, dispatcher or orchestration layer.
- **One owner per rule.** Severity, evidence, the decision and
  `REVIEW INCOMPLETE` belong to the Core. Publishing belongs to
  `review-publish-github`, execution to `review-runtime-check`, ticket
  reads to `review-requirements`. A mini-skill never redefines the Core's
  rules and the Core never reads a mini-skill's files.
- **Each Skill is self-contained** and independently installable; there is
  no shared tree to resolve at install time.
- **Runtime-neutral.** A Skill is a standard `SKILL.md`; any compatible
  runtime can use it, and an optional runtime adapter never changes review
  behavior.
- **One version per release.** Every Skill reports the release tag's
  `X.Y.Z` ([ADR §11](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/v3-architecture/adr-v3-review-core.md)).
- **Orchestration is the caller's.** The Skills do not decide when to run
  or how often. An implementing Agent never publishes a review to its own PR.

What v2 mechanisms were removed, and where each capability went:
[migration guide](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/migration-v2-to-v3.md).
See also [[Packaging-and-Portability]] and [[Benchmark-Testing]].
