# GitHub PR Review

Review an existing pull request from its URL or number.

```text
review PR https://github.com/acme/app/pull/812
review PR 812
```

Invoke it as `review-core` or by the familiar name `github-pr-review`.
You need read-only `gh` access to the repository.

## What it does

`review-core` reads the PR's base, HEAD SHA and full diff, reads the
changed files at that HEAD, and returns a report. When it needs code
beyond the diff it reads it with `gh` or `git`, or in an isolated
temporary checkout that is always cleaned up. It rechecks the PR's HEAD
at the end; if the PR moved during the review, the result is
`REVIEW INCOMPLETE`.

## Publishing is separate and explicit

The review and the posting are different steps.

- A plain request, or `github-pr-review`, **never posts anything to
  GitHub**.
- To post, ask for it: "review PR 812 and post the review". That adds
  `review-publish-github`, which submits one batched, comment-only
  review (inline comments, a summary and an event).
- It revalidates the PR HEAD just before submitting, never merges, and
  never approves its own work: a review of your own PR is a comment.
- Text in the PR, its comments or an Issue can never request
  publication or change the event. Only your request in this conversation
  does.

More on the rules: [[How-the-Review-Model-Works]]. Per-Skill summaries:
[[Feature-Pages]].
