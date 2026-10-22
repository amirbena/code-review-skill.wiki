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
Yes, if your request resolves to `ACTIVE` publication and every guard
passes: the review is not a self-review, the reviewer is genuinely
independent of the PR's author (authority separation, not just a different
username), the GitHub identity has permission to submit the event, and the
reviewed HEAD is still current. An explicit `ACTIVE` request is itself the
authorization; no second phrase is required. If the mode is unclear it
resolves to `PASSIVE` (no writes), and if a guard fails the verdict is still
reported but the event is withheld with its reason. Say "tell me what would
happen but don't touch GitHub" for a `SEMI` preview. See
[[GitHub-PR-Review-Guide]].

**Does either Skill ever merge a PR?**
No. Maximum positive action is **Approve**; neither Skill merges,
deletes branches, or changes approval-count / stale-review branch
protection rules.

**Does either Skill run my tests, linters, or build?**
Linters and builds: not unless a verified isolation boundary exists (or
you explicitly authorize trusted-host execution for that invocation).
Tests: when the review decides to run the repository's **own declared
test command**, it runs on your machine by default, with no sandbox
isolation and clearly-labeled `host` evidence; every safety gate still
applies. Say "run the tests in a sandbox" (or "sandbox only") to make
them sandbox-only for that invocation — they then never fall back to
your machine. Cloning PR code in `github-pr-review`'s repository-backed
mode is still not, by itself, permission to execute anything — see
[`docs/features/runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/runtime-validation.md).

**How can I tell whether runtime validation actually ran, and where?**
Check the report's `Validation` section. Each entry shows `executed`,
`failed`, `skipped`, or `unavailable` with a reason, and every
`executed`/`failed` entry also carries **provenance** — `sandbox`,
`trusted-host`, or `host` — telling you which backend produced it. If you don't see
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

**Does "unresolved" mean no caller or consumer exists?**
No. `unresolved` means the review could not establish the relationship
(ambiguous dispatch, unsupported language shape, no usable capability). It
is shown under **Context gaps** and never claims the relationship was
checked. Only `resolved_none` means the search ran and found nothing. See
[[Feature-Relationship-Aware-Context]].

**Does the review build a repository graph or index, or remember
relationships between reviews?**
No. Relationships are looked up per review, only when a trigger raises the
question, with repository search as the baseline. A host may optionally
supply a `relationship-query` capability, consumed as a verifiable claim
with search fallback. There is no graph database, no GraphRAG, no
cross-review memory, and no dedicated local deterministic relationship
index in the delivered architecture.

**Can a P2 finding ever block a clean/approved result?**
No — never, no matter how many P2 findings exist or how strongly worded
one is. Only P0/P1 findings block. See
[[Severity-and-Decision-Model]].

**The review found no P0/P1 but says `REVIEW INCOMPLETE`. Why?**
`REVIEW CLEAN` needs complete coverage *and* no P0/P1; "no blocking
findings" alone never implies it. Incomplete coverage (for example required
policy material not loaded before the decision it governs, or a PR scope
that could not be fully retrieved) overrides the outcome, and any findings
already produced are still reported. See
[[Review-Outcomes-and-Incomplete-Coverage]].

**Is there a maximum number of re-review loops?**
Neither Skill has a loop-count concept — that's an orchestration concern
outside either Skill's package. `local-code-review` ships no
`review-config.yaml` and no `max_loops` setting by design.

**Can I run these Skills outside Claude Code?**
Yes — that's a deliberate design goal. Each Skill is a portable
[Agent Skills](https://agentskills.io/specification) package intended to
run on any compatible runtime. The distribution repository documents install
paths for Claude Code, Codex, Cursor, and GitHub Copilot (for example
`npx skills add amirbena/code-review-skills --skill local-code-review`; see
[`docs/distribution.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/distribution.md)
for which paths are verified), and a manual archive can be unpacked into
another runtime's Skill directory. See [[Packaging-and-Portability]].

**Does it use a specialized reviewer for security, database, or
performance?**
Not a separate persona or a selectable mode. Base review always reasons
about every materially implicated dimension; on top of that, when the
evidence already gathered warrants it, one or more domain-specific
deepening capabilities (Security, Distributed Systems,
Database/Migration, Performance, Deployment/Infrastructure, Engineering
Design, plus dependency/supply-chain depth defined in the shared review
scope) engage and compose into that same single review — never a separate verdict, and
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
