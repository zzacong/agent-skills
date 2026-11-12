---
name: babysit-pr
description: Watch a pull request's checks until they finish, then diagnose failures. Use after creating, updating, or pushing a PR.
argument-hint: "[PR number or URL]"
---

# Babysit PR

Watch the specified PR, or the current branch's PR. Ask if ambiguous; confirm it
is open and record its URL, base repository, head branch, and SHA. Don't rerun
jobs or change the PR.

Watch PR checks and all Actions runs for that branch and SHA in the base
repository until they finish. Refresh the runs list, and start over if the head
changes. A failed watch isn't the end of the investigation. Report if there
are no checks or runs; treat failures, cancellations, skips, and pending checks
as non-success.

Report the PR URL, head SHA, and final status of each check. For failures,
inspect the failed job logs and include the relevant evidence, likely cause,
possible fix, and next step. Label inferences and say what needs inspection if
logs are inconclusive.
