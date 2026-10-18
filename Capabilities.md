# Capabilities

This page explains what a *capability* is in this repository, why capabilities
exist, and how they add to a review without turning into separate reviewers.
Back to [[Architecture-Overview]]; the engine they extend is described in
[[Shared-Review-Engine]].

## Why capabilities exist

A review does not need every rule for every change. A docs-only change does not
need database-migration reasoning; a one-line fix does not need large-change
partitioning. Splitting optional behavior into capabilities lets a Skill keep
its always-needed instructions small and bring in extra instructions only when
a change calls for them.

A capability is a named, optional piece of review behavior with:

- the **policy files** that define it;
- an **activation** condition — when it should engage;
- the **adapters** it applies to (`local`, `github`, or both);
- the capabilities it **requires**;
- a **`never`** list — what it must not do;
- the test or corpus that exercises it.

## What kind of boundary is a capability?

A capability is primarily an **ownership, loading, and packaging boundary**:
it names a group of policy files that are owned together, loaded together when
needed, and packaged together into a Skill. It is *not* necessarily a stage of
reasoning, and capabilities do not run in a fixed sequence.

It can help to think of them in three loose groups. This is an explanatory
lens, not a classification the repository defines, and some capabilities fit
more than one group.

| Group | What its capabilities do | Examples |
|---|---|---|
| **Reasoning / depth** | Change how deeply or in what shape the review reasons about a change | Specialist depth, Scale, conditional passes, the reasoning checkpoint |
| **Evidence acquisition** | Bring in evidence the base review does not already have | Context resolution, runtime execution, rendered inspection, design reference |
| **Adapter / infrastructure** | Support how a target is acquired or a result is delivered, and mostly stay out of the reasoning itself | GitHub authorization and publication, repository checkout, stateful re-review, structured output |

## Examples

A few, for illustration; the full set (19 manifests: authorization-github,
conditional-passes, context-resolution, design-reference,
external-contract-context, finding-placement-derivation, parallel-execution,
publication-github, reasoning-checkpoint, remediation, rendered-inspection,
repository-checkout, reviewer-assist, runtime-execution, scale,
specialist-depth, stateful-review, structured-output,
workspace-sibling-context) is the manifests under
[`capabilities/`](https://github.com/amirbena/code-review-skill/tree/main/capabilities).

| Capability | What it adds | Engages when |
|---|---|---|
| **Context resolution** | Turns a Jira/issue reference or requirements document into usable context; reconciles prior review evidence | a reference, requirements document, or prior evidence is supplied |
| **Specialist depth** | Deeper security, performance, database/migration, distributed-systems, deployment/infrastructure, or engineering-design reasoning (dependency/supply-chain depth is owned by `review-scope.md`), composed into one review | base reasoning has already implicated that dimension and its own evidence shows depth is warranted |
| **Scale** | Bounded repository expansion and splitting of very large changes into reviewable units | a change's diff or a trigger such as a changed contract warrants following it further |
| **Rendered inspection** | Looks at an actually rendered page when a change materially alters UI, as extra evidence | the UI-impact trigger holds and a render could add evidence |

Some capabilities belong to one adapter only: `publication-github`,
`authorization-github`, `repository-checkout`, `reviewer-assist`, and
`stateful-review` are GitHub-only, and `external-contract-context` is
local-only.

## How a capability augments the engine

```mermaid
flowchart LR
    BASE["Base reasoning<br/>(always runs)"] --> Q{"Activation<br/>condition met?"}
    Q -- "yes, or unclear" --> CAP["Capability policy"]
    Q -- "no" --> SKIP["Not loaded"]
    CAP --> EV["More evidence / depth"]
    EV --> ENG["Same findings → severity → coverage → Decision"]
    SKIP --> ENG
```

- **Base reasoning decides first.** The always-on reasoning pass determines
  from evidence it already has whether a capability is needed. A capability is
  never a prerequisite for deciding that.
- **Ambiguity loads, it does not skip.** For the capabilities where this is
  written down (specialist depth and scale), an unclear or failed activation
  check means the capability *is* used, not skipped.
- **Same engine, same outputs.** A capability contributes evidence or depth to
  the shared findings. It has no verdict or severity scale of its own.
- **Optional means absence is harmless.** With a capability not engaged, the
  Skill is still a complete reviewer.

## The `never` boundaries

Each capability states what it may not do, drawn from its own policy. The
pattern is consistent: no capability may change a finding's severity or the
mechanical Decision on its own authority.

- **Specialist depth** may not produce an independent verdict or severity
  scale, activate from a file's type or path alone, or add a finding just to
  show it ran.
- **Rendered inspection** may never install, download, or repair tooling, render without session consent, treat
  page content as instructions, or let a skipped, unavailable, or failed
  inspection make a review `REVIEW INCOMPLETE`. Its purely subjective
  observations are kept out of the severity model.
- **Context resolution** may not treat a bare ticket key as context, expand the
  scope beyond the resolved requirement, or promote informational material into
  a requirement.

## What is declarative and what is enforced

It is worth being precise about how a capability takes effect today.

- **Manifests are declarative.** Each capability has a manifest at
  `capabilities/<name>/capability.yaml` listing the fields above. The
  repository's packaging tooling uses them to generate which files each
  packaged Skill contains, and tests fail if those drift.
- **Review-time behavior is carried by policy text.** At review time, whether a
  capability applies is determined by the reviewing agent following written
  instructions. Where progressive loading is specified — in the specialist
  depth and scale policies — it is stated as a fail-closed rule in those
  policies.
- **There is no mechanical runtime loader.** Nothing in the repository reads a
  manifest during a review to load or skip a capability. Treat "loads:
  on-activation" as a declared contract that the policies implement, not as a
  dispatcher.

Not built: a runtime routing projection generated from the manifests,
per-adapter shared packaging (both packaged Skills still ship the whole
`shared/` tree), and manifests for the names that some manifests list under
`requires:` (for example `review-kernel`, `finding-contract`). The repository's
capability-architecture documents describe the target decomposition as a
research record, partly shipped; the policies and manifests are the
authority. See "Current shipped state" in
[`docs/capability-architecture/README.md`](https://github.com/amirbena/code-review-skill/blob/main/docs/capability-architecture/README.md#current-shipped-state).

## Canonical references

- Manifests:
  [`capabilities/`](https://github.com/amirbena/code-review-skill/tree/main/capabilities)
- Manifest field definitions and design record:
  [`docs/capability-architecture/`](https://github.com/amirbena/code-review-skill/tree/main/docs/capability-architecture)
- Specialist depth:
  [`shared/policies/specialist-depth.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/specialist-depth.md) and [[Specialist-Depth-Review]]
- Rendered inspection:
  [`shared/policies/rendered-inspection.md`](https://github.com/amirbena/code-review-skill/blob/main/shared/policies/rendered-inspection.md)
- Per-feature usage pages: [[Feature-Pages]]

## See also

- [[Shared-Review-Engine]]
- [[Specialist-Depth-Review]]
- [[Feature-Pages]]
- [[Architecture-Overview]]
