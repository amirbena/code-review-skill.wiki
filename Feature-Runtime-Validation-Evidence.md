# Feature: Runtime Validation Evidence

A [[Feature-Pages]] entry. This page explains the capability; it never
redefines it — see [[Feature-Pages]] for the canonical/Wiki boundary
statement that applies to every page in this pattern.

## What it does

Lets a review **execute one repository-declared test, lint, or
validation command**, and separately lets it run the smallest safe
reproduction of **one specific suspected finding** — both inside a
disposable, verified isolation boundary — and folds the result into the
review as bounded evidence. A passing run adds evidence only; it never
removes, downgrades, or rewrites a finding, and never changes the
verdict mapping.

## Why it exists

Static analysis alone sometimes leaves a reviewer unsure whether a
failing case actually reproduces, or whether the repository's own
declared check would catch a regression. This capability lets the
review confirm either, without becoming a merge gate or a mutation
capability itself.

## When it applies

**Conditional** — off unless every isolation gate is met (verified
filesystem isolation, no host-secret access, denied network, no
Git/GitHub mutation capability, bounded non-interactive limits,
disposable state, post-run mutation verification). Applies identically
to both Skills; there is no flag — you do not enable it per invocation,
you make it *possible* by having a declared command and a runtime
sandbox.

## How it works

- **Repository-command validation** — the reviewer resolves an exact
  command from the target repository's own instruction sources, runs it
  in isolation, and records `executed` / `failed` / `skipped` /
  `unavailable`, each with a reason when not `executed`.
- **Targeted finding validation** — for one eligible suspected finding,
  the reviewer attempts the smallest safe reproduction (preferring an
  existing repository test). Every finding then carries a validation
  state: `reasoned` (default, not rendered), `runtime-confirmed`, or
  `attempted-inconclusive`. A reproduction that disproves the suspicion
  raises no finding.
- Both states roll up into the finding's single **confidence** field,
  shown only when it is not the default `credible`.

## Important options / modes

There is no user-facing flag or option name — the reviewer applies both
mechanisms automatically when their gates are met. Command-source trust
is not payload trust: destructive, secret-dependent, service-dependent,
network-dependent, or interactive commands are always skipped with a
reason, never run unsandboxed.

## Example

```text
review my local changes; run the repository's declared lint/test check
if the runtime can isolate it
```

The `Validation` section of the report then states the outcome
(`executed`, `failed`, `skipped`, or `unavailable`) and, for any finding
that received targeted validation, its state.

## Related features

- [[Feature-Requirement-Coverage]] — a separate, also-conditional
  evidence dimension (task-completeness rather than runtime behavior).
- [[Feature-GitHub-Publication-and-Authorization]] — runtime validation
  is never itself a merge gate or publication authority; that boundary
  is owned there.

## Canonical references

- Usage guide: [`docs/features/runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/features/runtime-validation.md)
- Canonical semantics: [`shared/policies/runtime-validation.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/runtime-validation.md)
- Confidence rollup: [`shared/templates/finding.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/templates/finding.md), "Confidence and evidence state"
- Skill guides: [[Local-Code-Review-Guide]] · [[GitHub-PR-Review-Guide]]
