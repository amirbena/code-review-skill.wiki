# Getting Started

Practical first steps to install and use either Skill. If you are unsure
which one you want, read [[Choosing-a-Review-Skill]] first.

## 1. Install a Skill

Install from the generated distribution repository,
[`amirbena/code-review-skills`](https://github.com/amirbena/code-review-skills),
through your tool's own Skill or plugin mechanism. The portable path
uses the `skills` CLI; use `local-code-review` or `github-pr-review` for
`<name>`:

```bash
npx skills add amirbena/code-review-skills --skill <name>
```

Claude Code, Codex, Cursor, and GitHub Copilot also install from the same
distribution repository through their own plugin commands. Those exact
commands, how each tool updates, and which install paths have actually been
exercised versus only documented are maintained in
[`docs/distribution.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/distribution.md)
— the canonical install guide. Consult it rather than a copy here, because
update behavior differs per tool.

**Offline or archival only.** If managed installation is unavailable, you
can build or download a standalone archive and unzip it into your
runtime's Skill directory. See
[[Packaging-and-Portability]] ("Manual / offline installation").

## 2. Invoke it in plain language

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
- Optional capabilities (review context, runtime validation, parallel
  review, human-style output, delta re-review, fix prompts): [[Feature-Pages]]
  for orientation, and
  [`docs/features/`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/README.md)
  for usage guides
- Contributing to the repository itself: [[Development-Workflow]]
