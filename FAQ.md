# FAQ

Short, practical answers grounded in what's actually implemented. If an
answer here ever conflicts with a linked canonical file, the file wins —
see [[Repository-Documentation-Map]].

**Does `local-code-review` run automatically, e.g. on every save or
commit?**
No. It must never be invoked automatically. Every invocation — including
every re-review after a fix — requires fresh, explicit user approval
scoped to that one run. See
[`policies/invocation-approval.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/local-code-review/policies/invocation-approval.md).

**Can `local-code-review` post comments to my GitHub PR?**
No. It never touches GitHub, even when you supply an associated PR
reference — that reference is only used to reconcile prior findings as
context. Reading is read-only; there is no publishing path in this
Skill. Use `github-pr-review` for anything GitHub-facing.

**Can `github-pr-review` review and approve my own PR?**
It can review its own PR — analysis always runs and produces a real
verdict. It will **never** submit a formal `Approve` / `Request Changes`
on that work; the result may be published as an informational `COMMENT`
only. See
[`policies/review-authority.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-authority.md).

**If I ask it to "approve if clean," will it approve?**
Only if independently trusted authorization exists, scoped to that exact
PR/HEAD/action, from a source the reviewing agent doesn't control.
Natural-language phrasing like "approve if clean" expresses what you
*want*, not authorization to mutate GitHub — ambiguity always fails
closed to a non-mutating result. See
[[GitHub-PR-Review-Guide]].

**Does either Skill ever merge a PR?**
No. Maximum positive action is **Approve**; neither Skill merges,
deletes branches, or changes approval-count / stale-review branch
protection rules.

**Does either Skill run my tests, linters, or build?**
No — not even in `github-pr-review`'s optional repository-backed
checkout mode. Cloning PR code is not permission to execute it. Optional
runtime-validation evidence uses a repository-declared command under a
verified isolation boundary, and is bounded. When that isolation boundary
is unavailable, it stays `unavailable` by default; a user can explicitly,
out-of-band, and per-invocation authorize a bounded trusted-host
execution path instead, with no sandbox guarantees and clearly-labeled
evidence — see
[`docs/features/runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/runtime-validation.md).

**How can I tell whether runtime validation actually ran, and where?**
Check the report's `Validation` section. Each entry shows `executed`,
`failed`, `skipped`, or `unavailable` with a reason, and every
`executed`/`failed` entry also carries **provenance** — `sandbox` or
`trusted-host` — telling you which backend produced it. If you don't see
the section, or every entry is `skipped`/`unavailable`, nothing ran on
any machine. See [[Feature-Runtime-Validation-Evidence]].

**What happens if I give it a Jira ticket it can't reach?**
It stops that Jira-scoped path with an explicit `JIRA CONTEXT
UNRESOLVED` — it never infers the ticket's content from the key, branch
name, or PR title. Supplying no reference at all is fine and never
required. See [[Review-Context-and-Existing-Evidence]].

**Do I need to give it context (a ticket, an ADR) for a review to
work?**
No. Missing optional context never fails or degrades a review — it
proceeds on repository/diff-driven reasoning alone.

**Can a P2 finding ever block a clean/approved result?**
No — never, no matter how many P2 findings exist or how strongly worded
one is. Only P0/P1 findings block. See
[[Severity-and-Decision-Model]].

**Is there a maximum number of re-review loops?**
Neither Skill has a loop-count concept — that's an orchestration concern
outside either Skill's package. `local-code-review` ships no
`review-config.yaml` and no `max_loops` setting by design.

**Can I run these Skills outside Claude Code?**
Yes — that's a deliberate design goal. Each Skill is a portable
[Agent Skills](https://agentskills.io/specification) package intended to
run on any compatible runtime (Claude Code, Codex, Cursor, OpenCode).
See [[Packaging-and-Portability]].

**Does it use a specialized reviewer for security, database, or
performance?**
Not a separate persona or a selectable mode. Base review always reasons
about every materially implicated dimension; on top of that, when the
evidence already gathered warrants it, one or more domain-specific
deepening capabilities (Security, Distributed Systems,
Database/Migration, Performance, Dependency/Supply-Chain) engage and
compose into that same single review — never a separate verdict, and
never triggered merely by file type or path. See
[[Specialist-Depth-Review]].

**How is this different from CodeRabbit / Copilot / Bugbot / etc.?**
Those tools mostly compete on bug-finding quality inside a managed SaaS
product. This repository's durable focus is the **governance
protocol** — who may review, what exact state was reviewed, whether
review authority is valid, and how the final decision is produced — as a
portable, self-contained fallback that needs no external review service.
See [[AI-Code-Review-Landscape]] and
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md).
