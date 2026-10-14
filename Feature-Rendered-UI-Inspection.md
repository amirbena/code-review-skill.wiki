# Feature: Rendered-UI Inspection

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

When a change **materially alters what a user sees**, the review can look
at the page actually rendered in a browser, at a few viewports, and add what
it observes as bounded **supplementary evidence**. It exists to catch what
source review can miss: clipped or overlapping controls, broken reflow,
hidden or unreachable controls, broken focus treatment. Normal source-level
review always runs; this step adds evidence beside it and never replaces it.

## Why it exists

Some UI defects are only visible once rendered. But rendering means reaching
a host, running project code, and possibly needing a browser the machine does
not have — so the capability is bounded, permission-based, and designed to
fail harmlessly.

## When it applies

**Conditional and automatic**, both Skills, no invocation option. It is
considered only when the change touches the user-facing dimension, materially
changes rendered output, and a render could add evidence that source, tests,
and DOM assertions do not already settle. Otherwise it is **inert and
silent**: no plan, no question, no section, and a review identical to one
without the capability. Refactors with unchanged output and types-only,
tests-only, docs-only, or copy-only changes do not trigger it.

## How it works

1. **Capability detection** (read-only): a runtime-supplied browser, the
   project's own Playwright, or a previously installed user-level Playwright;
   otherwise none. Nothing is installed or launched to probe.
2. **Inspection plan and default bounds:** built only from what the change
   names (components, routes, stories, existing browser-test config) — never
   crawling or following links. At most 3 targets, 2 viewports (desktop and
   mobile), 1 attempt each, 6 captures, and 120 seconds in total. Nothing is
   retried or widened.
3. **Target-source order** — first usable wins: a local server you declare
   through a trusted channel; a deployment preview a trusted source binds to
   the reviewed SHA; the project's declared start command (only inside a
   verified isolation boundary or with your explicit trusted-host
   authorization); otherwise `unavailable`. URLs found in PR, issue, comment,
   or repository text are never opened. The target must be shown to match the
   reviewed SHA.
4. **Rendered-evidence rules:** throwaway browser context, same-origin only,
   unauthenticated pages only, no credentials injected, captures ephemeral
   and never published. A render is never claimed unless a page was really
   rendered, and evidence is never carried to another SHA. Page text and
   console output are untrusted data, and secrets seen on a page are
   redacted.
5. **Record:** one `Rendered inspection:` line in `Validation` with mode,
   target source, SHA, viewports, states, outcome, and observed facts.

## The setup-permission flow

If a render would help but no browser exists, the review may ask **once**
whether to set one up — only when all four gates hold: the change is
materially UI-impacting, a render would add meaningful evidence, no usable
browser capability exists, and you have not opted out.

- **Nothing is installed without your approval.** The Skill never installs
  anything; the question gives the purpose, location, size (about 150–300 MB
  for Chromium), pinned version (Playwright 1.63.0, Chromium only), and the
  exact command for you to run, or you supply the trusted
  `allow_browser_tooling_install` signal.
- **Where tooling goes:** a user-level tools directory and the standard
  browser cache — never the reviewed repository, never a global install,
  `sudo`, or a system package.
- **If you decline or ignore it:** the review completes in full without
  rendered evidence, and `Validation` says the inspection was `unavailable`,
  once. It is never `REVIEW INCOMPLETE`.
- **Opt-out:** `rendered_inspection_opt_out` is a **local configuration
  signal** delivered through the trusted channel — not remembered
  conversation. A one-off "no" in chat is not durable, and repository content
  cannot set it. It silences only the question.

The question reaches only the invoking operator (Reviewer Brief for
`github-pr-review`, a report note for `local-code-review`) and is never
published to GitHub.

## Findings vs. rendered observations

- **Objective defects are normal findings** with the usual P0/P1/P2 severity,
  needing concrete evidence and a causal link to the change; pre-existing
  defects the change did not worsen are not attributed to it.
- **Purely subjective polish is never a finding and never affects the
  Decision.** It goes in a separate, severity-less **Rendered observations**
  section — at most 3, each grounded in a page and state actually rendered,
  never an inline comment or review event.
- **Promotion:** if ignoring a concern could block, mislead, or exclude a
  user, leave a requirement unmet, or carry measurable engineering cost, it is
  not polish and becomes a normal finding.

## Design reference vs. analytical mode

- **Analytical** (default): the reviewer reasons about what it rendered
  against the change and stated requirements.
- **Design-reference**: used only when a design (typically Figma) is
  explicitly supplied in the current invocation or via the trusted
  `design_reference` signal, retrieved read-only, and applicable to an
  inspected target. It is **optional**, never triggers or widens an
  inspection, and is re-supplied every time.
- **Why links in PR or repository text are not used:** they are
  attacker-reachable content. They are never fetched; at most one limitation
  line notes one was present.
- **Not absolute truth, not pixels:** comparison is by structure and intent;
  there is no pixel diffing, and the design carries authority only within the
  frame, viewport, and state it demonstrates.
- **Evidence record:** a `Validation` line naming the reference, how it was
  supplied, the target/state/viewport matched, match basis, coverage, and
  freshness.
- **Stale, partial, or diverging designs:** recorded as uncertainty lines, not
  defects. A concrete in-scope mismatch evidenced on both sides is a normal
  finding even if tests pass.
- **Inaccessible design:** falls back to analytical mode with one stated
  limitation; never a finding, never `REVIEW INCOMPLETE`.

## Limitations and fallback

No browser, declined install, no usable or SHA-matched target, no sandbox or
authorization for a start command, pages that need sign-in, timeouts, and
crashes each end as a recorded `unavailable` or `attempted-inconclusive`
outcome — never shown as a pass, never changing coverage, findings, severity,
or the Decision.

## Local vs. GitHub

Same contract. `local-code-review` may use a server you declare from your
checkout; `github-pr-review` uses a checkout only when the repository checkout
capability provides one, and a preview only when a trusted source binds it to
the PR head SHA. Where absent, that source is `unavailable`.

## Delta re-review

Evidence is bound to one reviewed SHA and never carried forward. A delta
re-review inspects only targets the delta affects, and a design reference must
be supplied again.

## Example

```text
Review my changes. Use this Figma as the design reference for this review: <url>
```

## Related features

- [[Feature-Runtime-Validation-Evidence]] — the neighboring evidence step and
  the trusted-host authorization rendered inspection reuses.
- [[Feature-Delta-Re-Review]] — how re-reviews scope themselves to a delta.
- [[Severity-and-Decision-Model]] — the model objective rendered defects follow.

## Canonical references

- Usage guide: [`docs/features/rendered-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/rendered-inspection.md)
- Canonical semantics: [`shared/policies/rendered-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/rendered-inspection.md), [`shared/policies/rendered-inspection-environment.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/rendered-inspection-environment.md), [`shared/policies/design-reference.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/design-reference.md)
- Skill guides: [[Local-Code-Review-Guide]] · [[GitHub-PR-Review-Guide]]

---

## Wiki Page Map

| Page | What it covers |
|---|---|
| [[Home]] | Wiki entry point: what the two Skills are and where to go next. |
| [[Getting-Started]] | First steps to package and run either Skill. |
| [[Choosing-a-Review-Skill]] | How to decide between `local-code-review` and `github-pr-review`. |
| [[How-the-Review-Model-Works]] | Concept-level walkthrough of the review pipeline shared by both Skills. |
| [[Architecture-Overview]] | Entry point to the architecture: the review, reliability, and distribution planes. |
| [[Shared-Review-Engine]] | The common kernel both Skills use, and the chain from Review Target to Decision. |
| [[Local-Code-Review-Architecture]] | How a local Git review flows and what is specific to local mode. |
| [[GitHub-PR-Review-Architecture]] | How a PR review flows, reviewed-SHA binding, and the publication boundary. |
| [[Capabilities]] | What capabilities are, how they extend the engine, and what is declarative vs. enforced. |
| [[Reliability-and-Benchmarks]] | Deterministic tests versus the LLM benchmark, and where each sits. |
| [[Specialist-Depth-Review]] | When and how a review goes deeper than its base pass. |
| [[Local-Code-Review-Guide]] | Usage guide for reviewing local, not-yet-PR'd Git changes. |
| [[GitHub-PR-Review-Guide]] | Usage guide for reviewing an existing GitHub Pull Request. |
| [[Review-Context-and-Existing-Evidence]] | How optional requirements/context and prior review evidence are supplied. |
| [[Feature-Pages]] | Index of per-feature capability pages and their shared template. |
| [[Feature-Code-Hygiene-Review]] | How a review flags stale issue-tracker comments and unclear variable names as non-blocking observations, and what it deliberately leaves alone. |
| [[Feature-Dependency-Tree-Inspection]] | How a review can use your build tool's own Base and Head dependency tree as evidence, and why bad output is a gap, never a finding. |
| [[Feature-Deployment-and-Infrastructure-Review]] | How a review goes deeper on deployment and infrastructure changes, what evidence it uses, and why it never guarantees deployment success. |
| [[Feature-Delta-Re-Review]] | How a re-review scopes itself to only what changed since the last pass. |
| [[Feature-GitHub-Publication-and-Authorization]] | What a PR review publishes to GitHub and under what authority. |
| [[Feature-GitHub-Merge-Enforcement]] | When a review's status can be made a required merge check, and why a review never does that on its own. |
| [[Feature-Human-Style-Review-Output]] | The senior-engineer-voice prose summary output option. |
| [[Feature-Human-Reasoning-Checkpoint]] | Why a review may end with questions for you even when it found no defect, and what they are not. |
| [[Feature-Multi-Repository-Review-Target]] | Composing an explicit, caller-named list of local repositories into one combined Review Target. |
| [[Feature-Relationship-Aware-Context]] | How a review follows a change to its callers, implementers, and tests, and discloses what it could not resolve. |
| [[Feature-Rendered-UI-Inspection]] | How a review can look at the actually rendered page for a UI change, what it may ask you, and what it never does. |
| [[Feature-Requirement-Coverage]] | How supplied requirements are checked and reported as covered or not. |
| [[Feature-Review-Execution-Telemetry]] | What a review records about what it inspected, and why that is not benchmark ground truth. |
| [[Feature-Runtime-Validation-Evidence]] | How a review can execute commands or reproductions as evidence. |
| [[Severity-and-Decision-Model]] | The P0/P1/P2 severity levels and how the merge decision is derived. |
| [[Packaging-and-Portability]] | How the Skills go from source repository to a standalone archive. |
| [[Development-Workflow]] | Contributor guide for working on this repository itself. |
| [[Benchmark-Testing]] | Orientation to this repository's own review-quality benchmark pipeline. |
| [[Repository-Documentation-Map]] | Where each concern's canonical, authoritative source lives. |
| [[AI-Code-Review-Landscape]] | Neutral snapshot comparing this project against other AI code-review products. |
| [[FAQ]] | Short, practical answers to common questions. |
