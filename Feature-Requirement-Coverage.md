# Feature: Requirement Coverage

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

When you supply requirements or acceptance criteria, both Skills add a
requirement-by-requirement coverage section: each obligation is reported
as `implemented`, `partially_evidenced`, `not_evidenced`, or
`not_applicable`, with concrete code/test evidence, plus an overall
`complete` / `incomplete` signal relative to that task.

## Why it exists

A review can be defect-free and still leave part of the task undone.
This capability makes task-relative completeness visible and evidenced,
separately from code-quality findings — so "no bugs found" is never
confused with "the task is finished."

## When it applies

**Conditional** — activates automatically only when the resolved Review
Context includes *authoritative* requirements or acceptance criteria.
With no such contract, it is completely inert: no empty section, prompt,
signal, or false finding appears. Applies to both Skills identically.

## How it works

Each coverage row cites the originating clause plus the concrete
implementation or test evidence used for its status. This is separate
from review severity: missing coverage becomes a P0/P1/P2 finding only
when it independently meets the normal evidence, scope, and severity
rules — the mechanical review decision still depends only on P0/P1
findings, never on coverage status by itself.

## Important options / modes

No flag — supply the contract as review context (free text, or a
resolved Jira/GitHub Issue reference; see [[Review-Context-and-Existing-Evidence]]).
Only authoritative `requirement` / `acceptance_criteria` context
activates it; discussion or historical notes never do. `not_applicable`
distinguishes an explicitly excluded obligation from one whose
applicability can't be resolved from an ambiguous contract — the latter
carries an explicit `ambiguity` marker and keeps aggregate coverage
`incomplete`.

## Example

```text
review my local changes against these acceptance criteria:
- validate every write before persistence
- reject writes while the record is locked
```

```text
review PR #812 against GitHub Issue #799
```

## Related features

- [[Feature-Runtime-Validation-Evidence]] — a separate, also-conditional
  evidence dimension (runtime behavior rather than task completeness).
- [[Review-Context-and-Existing-Evidence]] — the broader context-resolution
  mechanism that requirement coverage builds on.

## Canonical references

- Usage guide: [`docs/features/requirement-coverage.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/requirement-coverage.md)
- Canonical semantics: [`shared/policies/requirement-coverage.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/requirement-coverage.md)
- Skill guides: [[Local-Code-Review-Guide]] · [[GitHub-PR-Review-Guide]]
