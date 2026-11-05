# The Skills

Nine v3 Skills plus two compatibility names. Each links to its contract in
the repository; this page only orients. Selection rules:
[[Choosing-a-Review-Skill]].

## Review Core

**[`review-core`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-core/SKILL.md)**
Reviews a local Git change or a GitHub PR, read-only, and returns
evidence-backed P0/P1/P2 findings and one mechanical decision. A plain
request runs it alone. Ask: "review this", "review PR 123".

## Mini-skills

Each adds findings or delivery to a Core review and requires `review-core`.

| Skill | Adds | Ask like |
|---|---|---|
| [`review-publish-github`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-publish-github/SKILL.md) | Posts the finished review to the PR as one batched, comment-only review. Never `auto`. | "review PR 123 and post the review" |
| [`review-requirements`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-requirements/SKILL.md) | Checks the change against a Jira key, GitHub Issue or acceptance criteria **you supply**, with a status per requirement. Reads are read-only. | "does this meet PROJ-123?" |
| [`review-deep-investigation`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-deep-investigation/SKILL.md) | Wider tracing, root cause, affected tests, failure and null paths. Runs no project code. | "trace this root cause all the way through" |
| [`review-suggestions`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-suggestions/SKILL.md) | Up to five non-blocking P2 maintainability and design suggestions. Never changes the decision. | "any maintainability suggestions?" |
| [`review-security`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-security/SKILL.md) | Auth, injection, secrets, crypto, trust boundaries, dependency and supply-chain risk, from traced evidence only. | "is this auth change safe?" |
| [`review-backend`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-backend/SKILL.md) | API contracts, databases and migrations, concurrency, performance, deployment and config. | "review the backend thoroughly" |
| [`review-frontend`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-frontend/SKILL.md) | UI behavior, state, accessibility; optional rendered inspection, which needs your consent first. | "check the loading, error and empty states" |
| [`review-runtime-check`](https://github.com/amirbena/code-review-skill/blob/release/v3/skills/review-runtime-check/SKILL.md) | Confirms a finding by running the smallest targeted test or reproduction. Sandboxed by default; host execution needs your explicit authorization for the named command, per run. Never `auto`. | "run the test that would confirm finding 2" |

## Compatibility names

| Name | Behavior |
|---|---|
| `local-code-review` | Thin wrapper: reviews local changes through `review-core`. |
| `github-pr-review` | Thin wrapper: reviews a PR through `review-core`. Never publishes; posting is `review-publish-github`, on request. |

Short per-Skill pages also live in the repository:
[`docs/features/`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/features/README.md).
