---
name: rebase-pr
description: Rebase an open pull request onto main, push it, then monitor its checks. Use when a PR is behind main before merge.
argument-hint: "[PR number or URL]"
---

# Rebase PR

Use the specified PR or the current branch's PR. Confirm it is open and targets
`main`; ask before proceeding if it targets another branch. Record its URL,
head branch, repositories, and head SHA. Require a clean working tree, check
out the PR head if needed, and verify the base and head remotes. Stop if either
is ambiguous or the head repository isn't writable.

Fetch the base repository's `main` and compare it with the local PR head. If
behind, rebase onto it. Resolve conflicts only when the PR's intent is clear;
otherwise abort and report without pushing. Check for ADR changes in `docs/adr`:
if their numbers clash with `main`, renumber the PR's ADRs and update references.
Run the repo's documented local checks if present; report failures without fixing
them.

If you rebased, stop if the PR head changed since you recorded it. Push to the
verified head remote with `--force-with-lease` pinned to that SHA; stop and
report if the lease rejects. If already up to date, skip both rebase and push.

Invoke `babysit-pr` with the PR URL and follow it to completion.
