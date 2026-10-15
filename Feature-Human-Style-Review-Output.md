# Feature: Human-Style Review Output

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

Renders the final human-facing **summary** in a concise senior-engineer
voice instead of the default structured shape: a short opening on merge
safety and the top concern, then what's good / what's concerning / what
to change in prose — each referenced finding keeping its `P0`/`P1`/`P2`
label. A companion option, `human_inline_findings`, extends the same
voice to `github-pr-review`'s inline comments.

## Why it exists

A full structured report is the right default for auditability, but a
short, readable verdict is often what's actually wanted when pasting a
result into a chat or a PR description, or skimming many reviews at
once.

## When it applies

**Explicitly requested, in natural language — no CLI flag.** Recognized
from a small, fixed phrase vocabulary (e.g. "review it like a senior
engineer", "use concise review comments"); anything outside that
vocabulary is ambiguous and does not set it. Applies to both Skills.
`local-code-review` re-renders its report's summary; `github-pr-review`
re-renders the final review summary comment (and the self-review
informational `COMMENT`), and also re-voices any finding rendered in
full in the review body (every finding in a passive review, or an
active-review finding with no valid inline anchor).

## How it works

`human_inline_findings`'s default is **derived** —
`explicit_value ?? human_review_output` — so turning on senior mode
turns it on too; state it explicitly only to opt out (or to opt into the
inline voice on its own, structured summary). It is presentation only in
both directions: finding detection, severity, identity, deduplication,
evidence, the mechanical decision, the GitHub review state, the
canonical fix/action anchor, and the batched publication order are all
unchanged.

## Important options / modes

| Invocation | Summary | Inline findings |
| --- | --- | --- |
| default | structured | structured template |
| `human_review_output` on | senior voice | senior voice (derived) |
| `human_review_output` on + `human_inline_findings=false` | senior voice | structured template |
| `human_review_output` off + `human_inline_findings=true` | structured | senior voice |

`local-code-review` has no inline-comment surface, so
`human_inline_findings` is inert there. The option is normalized from the
current invocation only — it never
carries over to a later review or re-review in the same conversation.
Publishing a previously-passive review that doesn't state a presentation
asks once (Senior/human or Structured) before publishing.

## Example

```text
review PR #812 like a senior engineer
```

## Related features

- [[Feature-GitHub-Publication-and-Authorization]] — this feature never
  changes what gets published, only its wording.

## Canonical references

- Usage guide: [`docs/features/human-review-output.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/human-review-output.md)
- Canonical semantics: [`shared/policies/invocation-options.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/invocation-options.md) ("`human_review_output` phrasings"), [`shared/templates/finding-rendering.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/templates/finding-rendering.md) ("Senior voice contract")
- Skill guides: [[Local-Code-Review-Guide]] · [[GitHub-PR-Review-Guide]]
