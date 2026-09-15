# Feature Pages

One lightweight Wiki page per mature, user-visible capability of either
Skill — what it does, why it exists, when it applies, and where its
canonical source lives. This index lists every feature page that exists
today and the reusable template they all follow.

## Canonical/Wiki boundary

**A feature page never duplicates
[`shared/policies/*`](https://github.com/amirbena/code-review-skill/tree/main/shared/policies)
or a Skill's own `policies/*` semantics; it summarizes and links.**
Contracts, exact behavior, schemas, and options stay in the repository —
a feature page is discovery and orientation only. This is the same rule
[[Repository-Documentation-Map]] states for the Wiki as a whole, applied
specifically to this pattern: if a feature page and its canonical source
ever appear to disagree, the canonical source is correct and the page has
a bug.

## The feature pages

| Feature page | Feature (`docs/features/`) | Skill(s) | Default / conditional / requested | Canonical semantics |
|---|---|---|---|---|
| [[Feature-Runtime-Validation-Evidence]] | [`runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/runtime-validation.md) | both | conditional — needs a declared command or an eligible suspected finding **and** a verified isolation boundary, or an explicit out-of-band trusted-host authorization when isolation is unavailable | [`runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/runtime-validation.md) · [`trusted-host-execution.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/trusted-host-execution.md) |
| [[Feature-Requirement-Coverage]] | [`requirement-coverage.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/requirement-coverage.md) | both | conditional — activates only when authoritative requirements or acceptance criteria are supplied | [`requirement-coverage.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/requirement-coverage.md) |
| [[Feature-Delta-Re-Review]] | [`delta-re-review.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/delta-re-review.md) | `github-pr-review` (local review reconciles a PR reference instead) | conditional — same reviewer + a reliable prior reviewed SHA | [`reviewer-delta-review.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/reviewer-delta-review.md) |
| [[Feature-GitHub-Publication-and-Authorization]] | [`github-review-publication.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/github-review-publication.md) | `github-pr-review` | default is non-mutating `PASSIVE`; an explicit `ACTIVE` request is itself sufficient authorization to publish, subject to reviewer independence + GitHub permission | [`review-action-authorization.md`](https://github.com/amirbena/code-review-skill/blob/main/skills/github-pr-review/policies/review-action-authorization.md) |
| [[Feature-Human-Style-Review-Output]] | [`human-review-output.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/human-review-output.md) | both | explicitly requested in natural language; presentation only | [`invocation-options.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/invocation-options.md) |

This is the first batch, chosen for maturity, existing canonical
documentation, cross-Skill representativeness, and no prior dedicated
Wiki page. It intentionally excludes `parallel-review.md`,
`fix-prompt.md`, `severity-description.md`, and `reviewer-brief.md` for
now — see the full capability catalog at
[`docs/features/README.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/README.md)
for every optional/advanced capability, documented or not yet
documented here.

## Feature lifecycle rule

A feature gets a new or updated Wiki page when it becomes a meaningful
user-visible capability with stable behavior — not on every PR that
merely touches it. This is a *consideration* alongside the
documentation-impact check in
[`policies/documentation-policy.md`](https://github.com/amirbena/code-review-skill/blob/main/policies/documentation-policy.md),
"Documentation impact for capability changes" — never a mandatory
checklist item or a merge blocker, and irrelevant for internal
refactors or implementation-only changes with no user-visible effect.

## The reusable template

Every feature page follows the same eight sections (headings may be
adjusted slightly to fit a feature's own shape, but the sequence and
intent stay fixed):

1. **What it does** — one-paragraph capability summary.
2. **Why it exists** — the problem or use case it addresses.
3. **When it applies** — trigger, Skill(s), default / conditional /
   requested.
4. **How it works** — the high-level flow only, not the full policy.
5. **Important options / modes** — user-relevant knobs only.
6. **Example** — one realistic, short invocation.
7. **Related features** — links to adjacent feature pages.
8. **Canonical references** — links to the owning
   `shared/policies/*` / Skill `policies/*` file(s) and the matching
   `docs/features/*.md` usage guide.

This template is documented once, here — an individual feature page
does not restate it.

## See also

- [[Home]] — overall Wiki navigation.
- [[Repository-Documentation-Map]] — where every kind of canonical
  content lives, including the boundary this page states for feature
  pages specifically.
- [[Local-Code-Review-Guide]] · [[GitHub-PR-Review-Guide]] — each links
  back to the feature pages relevant to that Skill.
