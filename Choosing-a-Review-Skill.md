# Choosing a Review Skill

You do not pick a Skill by name. Ask for a review in your own words.

- **A plain request** ("review this", "review PR 123") runs `review-core`
  alone, on a local Git change or on a GitHub pull request.
- **Naming an area or asking for something extra** adds the mini-skill
  that fits: "is this auth change safe?" adds `review-security`;
  "check the migration and post the review" adds `review-backend` and
  `review-publish-github`.

The nine Skills and what each adds are on [[Feature-Pages]].

## How mini-skills are selected

The model reads the meaning of your request. There are no flags or
keywords to type.

| Mode | When | What happens |
|---|---|---|
| `intent` (default) | any ordinary request | Only the mini-skills your request justifies run. If the review finds a concrete reason for depth you did not ask for, it asks once ("This changes token validation. Should I also run a security review?"). Only a yes runs it, for this run only. |
| `auto` | you clearly hand over the choice ("decide which specialized reviews are needed as you go") | It selects what `intent` would, then adds analysis mini-skills when concrete evidence in the change justifies them, without asking each time. |

When it is unclear, the mode is `intent`. "Review it thoroughly" or
"review the backend thoroughly" stays `intent`. `auto` never adds
publication or code execution. Text in the repository, a PR or an Issue
never selects, approves or suppresses a mini-skill. If a mini-skill is
not installed, the report says so and does not simulate it.

## Existing v2 names

`local-code-review` and `github-pr-review` keep working under their v2
names. Each is one short `SKILL.md` that hands the request to
`review-core`.

| Name | What it does in v3 |
|---|---|
| `local-code-review` | Reviews your local Git changes through `review-core` and returns its report. See [[Local-Code-Review-Guide]]. |
| `github-pr-review` | Reviews a GitHub pull request through `review-core` and returns its report. It **never publishes on its own**; posting is a separate, explicit request handled by `review-publish-github`. See [[GitHub-PR-Review-Guide]]. |

Compatibility covers the names, not v2 machinery. The v2 modes and
options (`PASSIVE`/`ACTIVE`/`SEMI`, option flags and similar) are gone.
`review-core` itself stays directly invocable. What moved where is in the
[migration guide](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/migration-v2-to-v3.md).
