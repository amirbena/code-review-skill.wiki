# Getting Started

## 1. Install

Skills are installed from the generated distribution repository,
[`amirbena/code-review-skills`](https://github.com/amirbena/code-review-skills),
through your tool's own Skill or plugin mechanism. The portable path uses
the `skills` CLI:

```bash
npx skills add amirbena/code-review-skills --skill review-core
```

Add a mini-skill the same way (for example `--skill review-security`). A
mini-skill needs `review-core` installed with it.

- **Published today: v2.x.** Until v3.0.0 is published, the distribution
  repository holds the v2.x line, where `<name>` is `local-code-review` or
  `github-pr-review`. Those v2 commands are the ones that have been
  verified.
- **From v3.0.0:** the same command works with `review-core`, each
  `review-*` mini-skill, and the two legacy names. Install evidence for
  v3 is recorded in
  [`docs/distribution.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/distribution.md)
  once the release exists; nothing about v3 installs is verified before
  that.

Tool-specific commands (Claude Code, Codex, Cursor, GitHub Copilot) and
update behavior are in [[Packaging-and-Portability]].

## 2. Ask in plain words

There is no command syntax. Ask for a review in your own words:

```text
review my local changes before I push
review PR 123
is this auth change safe?
review PR 123 and post the review
```

A plain request runs `review-core` alone. Naming an area or asking for
something extra adds the mini-skill that fits ([[Choosing-a-Review-Skill]]).
Posting to GitHub happens only when you ask for it.

## 3. Read the result

The report ends with one decision: `CHANGES REQUIRED` (any P0 or P1),
`REVIEW CLEAN`, or `REVIEW INCOMPLETE`. See [[Severity-and-Decision-Model]]
and [[How-the-Review-Model-Works]]. If a result looks wrong or a Skill
does not start, see [[FAQ]].
