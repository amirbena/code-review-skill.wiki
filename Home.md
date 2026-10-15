# code-review-skill Wiki

**code-review-skill** provides two portable **Code Review Agent Skills**
that share one review standard: one for local, not-yet-PR'd changes, one
for an existing GitHub Pull Request. Each Skill is a bundle of written
instructions that an AI agent follows, packaged as a standalone
[Agent Skills](https://agentskills.io/specification) archive that runs on
any compatible runtime (Claude Code, Codex, Cursor, OpenCode, …). Both
return evidence-backed **P0 / P1 / P2** findings and one decision. See the
repository
[README](https://github.com/amirbena/code-review-skill/blob/main/README.md).

| Skill | Reviews | Delivers |
|---|---|---|
| [`local-code-review`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/SKILL.md) | your local Git delta — committed, staged, unstaged, untracked | one structured report back to the caller |
| [`github-pr-review`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/SKILL.md) | an existing GitHub Pull Request | a report (passive), or inline comments + an Approve/Request Changes decision (active, only when explicitly requested) |

Not sure which one you need? See [[Choosing-a-Review-Skill]].

This Wiki is **explanatory and navigational only**. It summarizes and
links to the repository's canonical files and never defines review
behavior itself. If a page here ever disagrees with a repository file, the
repository file wins. Use the sidebar to browse every page.

## Where to start

**I want to use a Skill**
1. [[Getting-Started]] — install it and run a first review.
2. [[Local-Code-Review-Guide]] or [[GitHub-PR-Review-Guide]].
3. Optional capabilities (requirement coverage, runtime validation, delta
   re-review, …): [[Feature-Pages]].

**I want to understand how it works**
1. [[How-the-Review-Model-Works]] — the review pipeline, in concepts.
2. [[Architecture-Overview]] — the product, distribution, and benchmark
   architecture, with a reading path for each.
3. [[Severity-and-Decision-Model]] and [[Specialist-Depth-Review]].

**I want to contribute**
1. [[Development-Workflow]] — claiming work, branching, validation, PRs.
2. [[Repository-Documentation-Map]] — which repository file owns which rule.
3. [[Benchmark-Testing]] if your change touches review-quality measurement.

**I am an AI coding agent working on this repository**
1. Read [`AGENTS.md`](https://github.com/amirbena/code-review-skill/blob/main/AGENTS.md)
   first: its global invariants, instruction precedence, and task-routing
   table send you to the one policy under
   [`policies/`](https://github.com/amirbena/code-review-skill/tree/main/policies)
   that owns your task.
2. If you operate through a Skill, also read that Skill's `SKILL.md`; the
   shared rules it depends on are in
   [`shared/policies/`](https://github.com/amirbena/code-review-skill/tree/main/shared/policies).
3. Use [[Repository-Documentation-Map]] to find the canonical home of any
   concern, and [[Architecture-Overview]] for how the pieces fit. Treat the
   Wiki as orientation, never as a source of rules.

Quick answers: [[FAQ]]. Comparison with other AI code-review products:
[[AI-Code-Review-Landscape]].
