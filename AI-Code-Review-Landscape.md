# AI Code Review Landscape

**Research snapshot: 2026-09-13.** This page is a neutral engineering
landscape analysis, not a ranking and not marketing copy for
`code-review-skill`. Products in this space update their features
monthly or faster — treat every claim below as time-stamped to this
snapshot, verify current behavior against the product's own docs before
relying on it, and expect this page to age. It is Wiki-only (explanatory
material); it never defines `code-review-skill`'s own behavior — see
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md)
for that repository's own, longer-lived comparison document.

## How to read this page

Every claim is labeled:

- **Verified capability** — confirmed against the vendor's own current
  documentation or blog, fetched during this research pass.
- **Vendor claim** — stated by the vendor but not independently verified
  by us beyond reading their own materials.
- **Independent evidence** — from third-party coverage; treated as
  lower-confidence than a primary source.
- **Our interpretation** — a comparison or inference we drew, not a
  direct quote from any source.
- **`Unknown / not verified`** — used explicitly wherever we could not
  find reliable evidence, rather than inferring from marketing copy.

## Fundamental architectural difference (read this first)

`code-review-skill` is **not** a standalone SaaS product. It is a pair of
agent-skill definitions — Markdown/YAML instructions plus policy files —
that run *inside* an existing agent runtime (Claude Code, Codex, Cursor,
OpenCode, or any other Agent Skills-compatible host). It has no server,
no hosted webhook listener, no managed database, and no independent
review engine of its own; the runtime and its underlying model supply
the actual reasoning capability. Every other product on this page is a
standalone product with its own hosted infrastructure, its own review
engine, and its own webhook-driven trigger on the git host. This is a
category difference, not a missing feature — comparing
"deployment model" or "managed hosting" below is comparing a
prompt-and-policy package running inside your agent to a SaaS platform,
not two SaaS platforms to each other.

## Products covered

CodeRabbit, Qodo Merge (formerly PR-Agent), Greptile, GitHub Copilot code
review, Cursor Bugbot, Cursor Agent Review, and Amazon Q Developer code
review. No other competitor is added — none surfaced in this research
pass with verified, currently-active, materially comparable capability
beyond these seven.

## Comparison table

| Dimension | CodeRabbit | Qodo Merge | Greptile | GitHub Copilot code review | Cursor Bugbot | Cursor Agent Review | Amazon Q Developer code review |
|---|---|---|---|---|---|---|---|
| Review target / trigger | PR/MR opened, on GitHub/GitLab/Azure DevOps/Bitbucket (vendor claim, [pricing pages](https://checkthat.ai/brands/coderabbit/pricing)) | PR opened, via the open-source PR-Agent engine or managed Qodo Merge (vendor claim) | PR opened, GitHub/GitLab/Bitbucket (vendor claim) | PR review in GitHub, or file-diff review in editor, org-enabled (verified — [GitHub Copilot plans](https://github.com/features/copilot/plans)) | PR update (automatic or manual comment trigger), or pre-push via `/review-bugbot` (verified — [Cursor Bugbot docs](https://cursor.com/docs/bugbot)) | Local changes in-editor, after a commit or via `/agent-review` slash command (vendor claim, independent evidence) | Assigned task from an issue tracker (e.g. Jira) triggers branch + implementation + review request (vendor claim) — product is being sunset, see note below |
| Local vs. PR review | PR-only (vendor claim) | PR-only (vendor claim) | PR-only (vendor claim) | PR-only, plus in-editor file-diff review (verified) | PR-focused; a pre-push local mode exists via slash command (verified) | Local, in-editor only — explicitly the complement to Bugbot's PR-side review (verified) | PR/task-oriented; local-only mode `Unknown / not verified` |
| Context depth | Diff plus repository context; combines AI understanding with SAST-tool integration (vendor claim) | Diff-centric with a "context engine" as a paid add-on (vendor claim) | Indexes the **entire codebase** into a semantic graph before reviewing a PR — dependency tracing, git history, architectural patterns (vendor claim; independent evidence ranks it highest on raw bug-catch rate among reviewed tools) | Agentic tool-calling explores the repo, reads related files, traces cross-file dependencies before commenting (vendor claim, since a March 2026 architecture change) | Diff-focused; explicitly does not attempt full-codebase semantic indexing (`Unknown / not verified` beyond that) | Local editor context (open files, recent edits) (`Unknown / not verified` beyond that) | `Unknown / not verified` |
| Prior-review / delta awareness | `Unknown / not verified` | `Unknown / not verified` | Vendor states it "learns from how teams accept or reject feedback" (vendor claim) | Automatic resolution of addressed comments across pushes (vendor claim) | Reads existing PR comments to avoid duplicating findings; local pre-push runs sync findings to the remote PR review via patch-ID matching (verified) | `Unknown / not verified` | `Unknown / not verified` |
| Custom repo instructions | Vendor claim: "custom instructions" (Pro tier and above) | `Unknown / not verified` at the free/PR-Agent tier; managed tier claims more | `Unknown / not verified` | `instructions.md`-based custom instructions, Business/Enterprise (verified) | Three merged rule layers: team-wide, per-project `.cursor/BUGBOT.md` (including nested directories), and learned/manual rules taught via `@cursor remember` (verified) | Shares Cursor's general rules system (`Unknown / not verified` specifics for Agent Review) | `Unknown / not verified` |
| Severity / decision model | Line-by-line comments on bugs/security/performance; no confirmed formal blocking-severity taxonomy (`Unknown / not verified` beyond that) | Severity ratings on review comments (vendor claim); no confirmed formal blocking rule | `Unknown / not verified` formal severity taxonomy | `Unknown / not verified` formal severity taxonomy | Explicitly limited to real bugs (logic errors, security, race conditions, null derefs, edge cases, error handling) and intentionally ignores style/formatting/low-severity items (verified); status defaults to `neutral` even when issues are found — an admin must opt in to fail-on-unresolved-issues to block merges (verified) | `Unknown / not verified` | `Unknown / not verified` |
| Output & fix capability | Inline comments, one-click fix suggestions, sequence diagrams, and (2026) an "Issue Planner" generating a coding plan from a Linear/Jira/GitHub/GitLab issue (vendor claim) | Inline comments with proposed replacement code via an "improve" command (vendor claim) | Inline patch suggestions plus a PR-level summary (vendor claim) | Inline PR comments; smart commit messages for applied suggestions (vendor claim) | Inline comments; optional **Autofix** spawns an autonomous Cloud Agent in an isolated VM to test, patch, and propose a fix, capped at 3 attempts per PR (verified) | Inline in-editor findings before commit/push (vendor claim) | Code fixes suggested for scanned vulnerabilities (OWASP Top 10) (vendor claim) |
| Reviewer/implementer separation | N/A — CodeRabbit is the reviewer, not the implementer, by construction (our interpretation) | Same | Same | Same, though Copilot can also act as the *implementer* in a separate capacity (agent mode) — no confirmed built-in guard preventing the same Copilot session from implementing and then reviewing its own PR (`Unknown / not verified`) | Same reviewer/implementer separation as GitHub Copilot's case: Cursor Agent can implement, and Bugbot/Agent Review can review — no confirmed self-review guard comparable to `code-review-skill`'s (`Unknown / not verified`) | Same caveat as Bugbot | Q Developer could both implement (branch + code) and request review for the same task per its own task-assignment flow — no confirmed independent-reviewer guard (`Unknown / not verified`) |
| Human-control model | Posts automatically on PR open, plus manual `/review` commands and inline user feedback the tool "learns" from (vendor claim) | Automatic on PR open, plus manual `/improve` etc. commands (vendor claim) | Automatic on PR open (vendor claim) | Org-admin opt-in at the policy level, then automatic or manual on PR (verified) | Automatic (configurable to once-per-PR), manual comment trigger, or API-triggered (verified) | Automatic-on-commit (if enabled), manual slash command, or via Source Control tab (vendor claim, independent evidence) | `Unknown / not verified` |
| CI/merge enforcement | `Unknown / not verified` formal required-check mechanism; likely via GitHub status checks (our interpretation) | `Unknown / not verified` | `Unknown / not verified` | `Unknown / not verified` formal blocking mechanism beyond posted comments | Publishes a GitHub/Bitbucket/Azure status check; **defaults to `neutral`** even with issues found — blocking requires explicit admin opt-in (verified) | N/A — pre-commit, not a CI gate (our interpretation) | `Unknown / not verified` |
| Portability / runtime coupling | Hosted SaaS, tied to CodeRabbit's own service; not runtime-portable (our interpretation from public docs) | Hosted **or** self-hosted via the open-source PR-Agent engine with your own LLM API keys (verified — a genuine portability differentiator among these products) | Hosted SaaS (our interpretation) | Tied to GitHub's own platform and Copilot licensing/credits (verified) | Tied to Cursor's own platform and billing (verified) | Tied to Cursor's editor (verified) | Tied to the AWS/Q Developer platform; being sunset, see note below (verified) |
| Extensibility | Custom instructions, 40+ linters integrated (Pro tier, vendor claim) | Open-source engine is directly modifiable by self-hosters (verified, structurally) | `Unknown / not verified` beyond configurable rules | `instructions.md` custom instructions (verified) | Three-layer merged rules, taught via natural-language `@cursor remember` (verified) | Shares Cursor's rules system (`Unknown / not verified` specifics) | `Unknown / not verified` |
| Security / privacy / deployment | Enterprise tier offers self-hosting, SSO/SAML, RBAC, audit logs, EU deployment (vendor claim) | Self-hosting is available even outside the paid enterprise tier, by design of the open-source engine (verified, structurally) | `Unknown / not verified` beyond a standard SaaS security page | Inherits GitHub/Microsoft enterprise security posture (our interpretation) | Documents a "Legacy Privacy Mode" that is explicitly incompatible with Autofix's storage requirement (verified) | Inherits Cursor's editor-level privacy settings (`Unknown / not verified` specifics) | `Unknown / not verified`; the product itself is being discontinued (see below) |

## Capabilities these competitors have that `code-review-skill` currently lacks

Verified or vendor-claimed, and genuinely absent from this repository
today — listed plainly rather than minimized:

- **Managed SaaS hosting with automatic PR-open triggering.** CodeRabbit,
  Qodo Merge (managed), Greptile, GitHub Copilot, and Cursor Bugbot all
  post automatically the moment a PR opens, with no explicit invocation.
  `code-review-skill` never runs automatically — `local-code-review`
  requires fresh explicit approval every time, and nothing in this
  repository listens for a webhook. This is a deliberate governance
  choice here (see [[FAQ]]), not an oversight, but it is a real
  capability gap for a team wanting zero-touch automatic review.
- **Full-codebase semantic indexing ahead of review time.** Greptile's
  differentiator — a persistent semantic graph of the whole repository
  built before any specific PR — is a heavier, more expensive investment
  than this repository's bounded, on-demand repository-expansion model
  (`shared/policies/repository-expansion.md`), which inspects a bounded
  ring of related files only when a specific expansion trigger fires
  during that one review.
- **IDE-native automatic local triggering.** Cursor Agent Review can run
  automatically after every local commit inside the editor. This
  repository's closest analogue, `local-code-review`, is opt-in by
  design and never fires on its own.
- **One-click autonomous autofix in an isolated cloud VM.** Cursor
  Bugbot's Autofix spawns a cloud agent to patch and verify a fix
  automatically. `code-review-skill` is deliberately read-only in both
  Skills — it never edits, patches, or commits, even optionally.
- **Broad enterprise SaaS deployment options** (self-hosted enterprise
  tier with SSO/SAML/RBAC/audit logs/EU residency as a *product feature*
  a vendor operates for you). `code-review-skill` has no server to
  deploy or operate at all — see "Fundamental architectural difference"
  above; there is no equivalent axis to compare directly.
- **Native multi-repo enterprise governance dashboards.** `Unknown / not
  verified` in detail for any of the seven products, but several
  (CodeRabbit, GitHub Copilot Enterprise) market org-wide policy
  controls and reporting that this repository — a set of files consumed
  by an agent runtime, not an operated service — has no equivalent of.

## Where `code-review-skill` differs by design, not by feature gap

These are architectural choices this repository makes deliberately, per
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md)
§3–§6 — listed here for contrast, not as a claim that they make this
repository "better":

- **Explicit reviewer/author separation with self-review analysis
  allowed but self-approval withheld.** None of the seven products
  researched here document an equivalent explicit authority-based
  self-review guard (each is marked `Unknown / not verified` above) —
  this is the clearest verified governance-feature gap in the other
  direction.
- **A documented non-mutating default with a separate, explicit,
  independently-sourced authorization gate before any Approve/Request
  Changes is submitted.** Several competitors post automatically and
  some publish comments/statuses by default; the authorization-scoped
  gate model here is comparatively unusual, based on available
  documentation.
- **A portable fallback with no required external review service.**
  Qodo Merge's open-source self-hosting is the closest comparator among
  the seven; the rest are tied to their own hosted service.
- **Evidence-driven specialist depth instead of a file-type router.**
  This repository now composes base semantic review with 0..N
  domain-specific deepening capabilities (Security, Distributed Systems,
  Database/Migration, Performance, Dependency/Supply-Chain — see
  [[Specialist-Depth-Review]]), activated by what the change's own
  evidence shows, not by which file extension or path matched. This is
  an architectural framing difference, not a claim of superior detection
  accuracy: CodeRabbit's SAST-tool integration and Greptile's
  full-codebase semantic graph (see "Context depth" above) pursue depth
  through different mechanisms, and no head-to-head accuracy comparison
  exists here — this is `Our interpretation` of a structural difference,
  not an `Independent evidence` claim about output quality.

## Note: Amazon Q Developer is being discontinued

As of this snapshot, AWS has announced Amazon Q Developer's IDE plugins
and paid subscriptions are being wound down: new signups closed
2026-05-15, and full end-of-support is 2026-04-30→2027-04-30, with AWS
steering customers to a new, separately-branded product ("Kiro") for
agentic development. See AWS's own announcement:
[Amazon Q Developer end-of-support announcement](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/).
Its code-review capability is included in this table for completeness
per the original research scope, but it should not be read as a
currently-growing comparator.

## Official sources used

- CodeRabbit — pricing/plan pages (aggregator-sourced; no single
  official CodeRabbit blog/doc URL was fetched directly in this pass —
  treat CodeRabbit rows as **vendor claim** via secondary summarization,
  lower confidence than the fetched primary sources below).
- Qodo Merge — aggregator/community summaries of the Qodo Merge /
  PR-Agent product and its February 2026 multi-agent architecture
  (vendor claim via secondary summarization).
- Greptile — aggregator/community summaries of Greptile's codebase-graph
  approach and 2026 version updates (vendor claim via secondary
  summarization).
- GitHub Copilot code review — fetched directly:
  [github.com/features/copilot/plans](https://github.com/features/copilot/plans).
- Cursor Bugbot — fetched directly:
  [cursor.com/docs/bugbot](https://cursor.com/docs/bugbot).
- Cursor Agent Review — aggregator/community summaries distinguishing it
  from Bugbot (vendor claim via secondary summarization; no official
  Cursor doc page dedicated to Agent Review was fetched directly in this
  pass).
- Amazon Q Developer — fetched directly:
  [aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement](https://aws.amazon.com/blogs/devops/amazon-q-developer-end-of-support-announcement/).

Rows sourced only through aggregator/community summarization (not a
directly fetched primary source) are marked **vendor claim** rather than
**verified capability** throughout the table above, per this page's
labeling convention — treat them as lower-confidence and re-verify
against the vendor's own current documentation before relying on them.

## This repository's own comparison document

This Wiki page is 2026-dated web research. The repository's own
[`docs/CODE_REVIEW_COMPARISON.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/CODE_REVIEW_COMPARISON.md)
is permanent repository documentation that explains *why* these two
Skills exist as a governance layer, independent of any single vendor's
current feature set — read it for the durable argument; read this page
for a dated snapshot of specific competitors.

---

## Wiki Page Map

| Page | What it covers |
|---|---|
| [[Home]] | Wiki entry point: what the two Skills are and where to go next. |
| [[Getting-Started]] | First steps to package and run either Skill. |
| [[Choosing-a-Review-Skill]] | How to decide between `local-code-review` and `github-pr-review`. |
| [[How-the-Review-Model-Works]] | Concept-level walkthrough of the review pipeline shared by both Skills. |
| [[Architecture-Overview]] | Component-level map of how the repository's pieces fit together. |
| [[Specialist-Depth-Review]] | When and how a review goes deeper than its base pass. |
| [[Local-Code-Review-Guide]] | Usage guide for reviewing local, not-yet-PR'd Git changes. |
| [[GitHub-PR-Review-Guide]] | Usage guide for reviewing an existing GitHub Pull Request. |
| [[Review-Context-and-Existing-Evidence]] | How optional requirements/context and prior review evidence are supplied. |
| [[Feature-Pages]] | Index of per-feature capability pages and their shared template. |
| [[Feature-Delta-Re-Review]] | How a re-review scopes itself to only what changed since the last pass. |
| [[Feature-GitHub-Publication-and-Authorization]] | What a PR review publishes to GitHub and under what authority. |
| [[Feature-Human-Style-Review-Output]] | The senior-engineer-voice prose summary output option. |
| [[Feature-Requirement-Coverage]] | How supplied requirements are checked and reported as covered or not. |
| [[Feature-Runtime-Validation-Evidence]] | How a review can execute commands or reproductions as evidence. |
| [[Severity-and-Decision-Model]] | The P0/P1/P2 severity levels and how the merge decision is derived. |
| [[Packaging-and-Portability]] | How the Skills go from source repository to a standalone archive. |
| [[Development-Workflow]] | Contributor guide for working on this repository itself. |
| [[Benchmark-Testing]] | Orientation to this repository's own review-quality benchmark pipeline. |
| [[Repository-Documentation-Map]] | Where each concern's canonical, authoritative source lives. |
| [[AI-Code-Review-Landscape]] | Neutral snapshot comparing this project against other AI code-review products. |
| [[FAQ]] | Short, practical answers to common questions. |
