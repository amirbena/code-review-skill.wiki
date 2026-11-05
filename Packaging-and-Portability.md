# Distribution, Installation and Updates

How the Skills reach you, and what has actually been verified. The
authoritative install guide, with every tool's commands and the evidence
matrix, is
[`docs/distribution.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/distribution.md).

## Status

v3.0.0 is being released. **Until it is published, the distribution
repository holds the v2.x line, and no v3 install path has been verified.**
Install evidence for v3 is recorded in `docs/distribution.md` after the
release.

## How it is built

```text
source repository (amirbena/code-review-skill)
       ↓  deterministic build, one self-contained archive per Skill
amirbena/code-review-skills   (generated, never edited by hand)
       ↓
skills CLI / Claude Code / Codex / Cursor / GitHub Copilot
```

- Every folder under `skills/` is packaged on its own: eleven archives
  (`review-core`, the eight mini-skills, `local-code-review`,
  `github-pr-review`), each with `SKILL.md` at its root and no shared
  tree. The same input always gives byte-identical output.
- One plugin carries all Skills, and each can also be installed alone with
  the skills CLI. A mini-skill states that it requires `review-core`.
- Every Skill reports one version: the release tag's `X.Y.Z`. It is
  stamped into the packaged copy; the source is not edited to build.
- The source repository stays canonical for development, issues and
  releases; consumers install from the distribution repository.

## Install

```bash
npx skills add amirbena/code-review-skills --skill <name>
```

`<name>` is `review-core`, a `review-*` mini-skill, or one of the legacy
names. (v2.x today: `local-code-review` or `github-pr-review`.) For Claude
Code, Codex, Cursor and GitHub Copilot use the plugin commands in
`docs/distribution.md`.

## Updating

Updates happen only when a release is published. Each tool updates in its
own way: `npx skills update` manages Skills installed by the skills CLI and
does not update plugin installs of the other tools. If in doubt, reinstall
from the distribution repository. `docs/distribution.md` records which
update paths were verified; an unrecorded path is not assumed to work.

## Which release do I have?

The installed `SKILL.md` carries it in its frontmatter
`metadata.version`. In the distribution repository, `DISTRIBUTION.json`
records the version, source commit and a content hash, and tags `vX.Y.Z`
match the source releases. v2.x tags stay installable if you want to stay on v2.

## Manual / offline

Only when managed install is unavailable: download `<name>-skill.zip` from
the [source releases](https://github.com/amirbena/code-review-skill/releases)
and unzip it into your runtime's Skill directory. This is not equivalent
to a managed install: no update command applies, and no install
verification applies.

## Portability

A Skill is a canonical directory-based `SKILL.md` that runs on any Agent
Skills-compatible runtime. External needs are described as capabilities
(for example "read-only GitHub access"), not vendor tool names. An
optional runtime adapter may improve discovery for one tool but never
changes review behavior. Architecture: [[Architecture-Overview]].
