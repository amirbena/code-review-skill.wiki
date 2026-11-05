# FAQ and Troubleshooting

## Basics

**Which Skill should I use?** Just ask for a review. A plain request runs
`review-core`; naming an area adds the matching mini-skill
([[Choosing-a-Review-Skill]]).

**Do I have to change from `local-code-review` / `github-pr-review`?** No.
Both names keep working as thin wrappers over `review-core`. Compatibility
covers the names, not v2 modes and options.

**How do I install it?** `npx skills add amirbena/code-review-skills --skill review-core`,
available from v3.0.0. Until then the published line is v2.x
([[Packaging-and-Portability]]).

**Does it change my code?** No. It is read-only: no edits, commits,
pushes, merges or GitHub changes. Posting a review happens only through
`review-publish-github`, only when you ask.

**Does it run automatically?** Never. Every run needs your request, and
the Skill does not start another review by itself.

**What happened to `PASSIVE` / `ACTIVE` / `SEMI`?** Gone. A plain review
never publishes; ask to post and `review-publish-github` does it. There is
no preview mode: the report is the preview.

## Troubleshooting

**A mini-skill was not used.** If it is not installed the report says so
and does not simulate it. If it is installed but not selected, ask for what
it does in plain words ("check this against PROJ-123"). `review-publish-github`
and `review-runtime-check` never run unless you ask for publishing or for
running something.

**`REVIEW INCOMPLETE`.** The target or a changed file could not be read, a
PR's HEAD moved during the review, or a selected mini-skill lacked its
input (for example an unresolvable ticket). The report names the cause.
Fix it and ask again; a re-review is a new request
([[How-the-Review-Model-Works]]).

**A PR review fails to start.** It needs read-only `gh` access to the
repository (`gh auth status`).

**Nothing was posted to my PR.** Expected: posting needs an explicit
request. Say "review PR 123 and post the review".

**Can it run my tests?** Only `review-runtime-check`, and only when you
ask. It is sandboxed by default; running on your host needs your explicit
authorization for the named command, each time.

**It did not find a bug I know about.** A review is not a proof. Tell it
what to look at ("trace this root cause all the way through"), or open an
issue with a reproducible case; missed defects are what the benchmark
tracks ([[Benchmark-Testing]]).

**Where is the v2 documentation?** v2.x stays installable from its tags in
the distribution repository. The migration guide maps v2 features to v3:
[`docs/migration-v2-to-v3.md`](https://github.com/amirbena/code-review-skill/blob/release/v3/docs/migration-v2-to-v3.md).
