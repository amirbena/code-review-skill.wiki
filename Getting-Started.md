# Getting Started

Practical first steps to use either Skill. For the "which one do I want"
question, see [[Choosing-a-Review-Skill]] first if you're unsure.

## 1. Package the Skill you need

Both Skills live in one repository but are packaged as separate,
standalone archives. From the repository root:

```bash
./scripts/package-skills.sh local    # -> dist/local-code-review-skill.zip
./scripts/package-skills.sh github   # -> dist/github-pr-review-skill.zip
./scripts/package-skills.sh all      # both
```

PowerShell: `./scripts/package-skills.ps1 <local|github|all>`. See
[[Packaging-and-Portability]] for what actually goes into an archive.

## 2. Install it into your runtime

Unzip the archive directly into your runtime's Skill directory — each
archive already keeps `SKILL.md` at its own root:

- Claude Code: `.claude/skills/<name>/`
- generic Agent Skills runtimes: `.agents/skills/<name>/`
- Cursor: `.cursor/skills/<name>/`
- OpenCode: `.opencode/skills/<name>/`

## 3. Invoke it in plain language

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
actually ran and on which backend (`sandbox` or `trusted-host`) — see
[[Feature-Runtime-Validation-Evidence]].

## Where to go next

- Full per-Skill onboarding: each Skill's own README —
  [`skills/local-code-review/README.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/README.md),
  [`skills/github-pr-review/README.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/README.md)
- Optional/advanced capabilities (review context, runtime validation,
  parallel review, human-style output, delta re-review, fix prompts):
  [`docs/features/`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/README.md)
- Contributing to the repository itself: [[Development-Workflow]]
