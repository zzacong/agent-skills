---
name: housekeeping
description: Update main and remove merged worktrees and branches.
disable-model-invocation: true
---

# Housekeeping

This authorizes deleting merged local worktrees and local and remote branches;
ask before removing anything else.

Stay in the current directory. If not on `main`, switch only in the primary
worktree with a clean working tree; otherwise stop. Fetch and prune all remotes,
then fast-forward `main` to its upstream if behind. Stop if the upstream is
missing, has diverged, or the update fails.

Identify branches merged into the fetched upstream `main`: their tip is either
an ancestor or confirmed by a merged PR targeting that `main`, including squash
merges. Leave unverified squash merges alone. Protect `main` and every remote's
default branch.

Remove clean, unlocked linked worktrees for merged branches, then delete merged
local branches and merged branches on all remotes. Preserve dirty or locked
worktrees and their branches, and branches checked out elsewhere. Never force
worktree removal; force-delete a local branch only when its exact tip is verified
as squash-merged. Lease remote
deletions against the inspected tip to protect concurrent changes.

Report what was updated, removed, and skipped, with reasons.
