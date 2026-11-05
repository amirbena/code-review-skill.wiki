# Local Code Review

Review changes that are not in a PR yet: committed work on your branch,
staged and unstaged edits, and untracked files.

```text
review my local changes before I push
review my branch against main
```

Invoke it as `review-core` or by the familiar name `local-code-review`;
both run the same review ([[Choosing-a-Review-Skill]]).

## What it reads

`review-core` finds the base (the base you name, else the merge-base with
the branch's upstream, else with the default branch), then collects
committed, staged, unstaged and untracked changes separately and records
the base and HEAD it reviewed. It reads the diff and each changed text
file at the reviewed revision, plus the repository's own instruction
files as conventions only.

## What it will not do

It is read-only: no edits, commits, pushes, merges or branch changes.
It runs only when you ask, every time. A local change cannot be
published to GitHub. If the diff cannot be fully read, the result is
`REVIEW INCOMPLETE`, never a clean review.

## Getting more

Ask for what you need and the matching mini-skill is added: "does this
meet PROJ-123?", "is this auth change safe?", "run the test that would
confirm finding 2". Ask for a machine-readable result and the report
ends with the JSON result. Details: [[Feature-Pages]],
[[How-the-Review-Model-Works]].
