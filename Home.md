# code-review-skill Wiki

**code-review-skill** is a small, read-only **Code Review Agent Skill**,
`review-core`, plus eight optional `review-*` mini-skills for extra depth
and delivery. It reviews a local Git change or a GitHub pull request and
returns evidence-backed **P0 / P1 / P2** findings and one decision. Each
Skill is a standard [Agent Skills](https://agentskills.io/specification)
`SKILL.md` that runs on Claude Code, Codex, Cursor, OpenCode and other
compatible runtimes.

> **Status.** v3 is finished on the `release/v3` branch and ships as
> v3.0.0. Until that release is published, the published line is v2.x, and
> v3 install steps are not yet verified. See [[Packaging-and-Portability]].

## Coming from v2?

The two v2 names still work: **`local-code-review`** and
**`github-pr-review`** stay as thin wrappers that delegate to
`review-core`. You do not have to change how you invoke them. See
[[Choosing-a-Review-Skill]] and the
[migration guide](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/migration-v2-to-v3.md).

## Where to start

**Use it**
1. [[Getting-Started]]: install and run a first review.
2. [[Choosing-a-Review-Skill]]: what to ask for, and how mini-skills are chosen.
3. [[Local-Code-Review-Guide]] or [[GitHub-PR-Review-Guide]].
4. [[Feature-Pages]]: the nine v3 Skills in one place.

**Understand it**
1. [[How-the-Review-Model-Works]]: the review, its safety rules, and incomplete reviews.
2. [[Severity-and-Decision-Model]]: P0/P1/P2 and the decision.
3. [[Architecture-Overview]]: Core, mini-skills and rule ownership.
4. [[Benchmark-Testing]]: how review quality is measured.

**Contribute**
1. [[Development-Workflow]]: claiming work, branches, validation, PRs.
2. [[Repository-Documentation-Map]]: which file owns which rule.

Quick answers and troubleshooting: [[FAQ]].

This Wiki is explanatory. It summarizes and links to the repository's
files and never defines review behavior itself. If a page here disagrees
with a repository file, the repository file wins.
