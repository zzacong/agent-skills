---
name: tidy
description: Update main and remove merged worktrees and branches.
disable-model-invocation: true
---

# Tidy

This invocation authorizes deleting merged local worktrees and branches and
remote branches. Ask before removing anything else.

1. If not on `main`, switch to it only in the primary worktree, with a clean
   working tree and without changing directory. If in a linked worktree, or if
   the switch cannot be made safely in place, stop and report why; never change
   directory to another worktree. Fetch and prune all remotes. Identify `main`'s
   upstream; if it is behind, fast-forward only. Stop if the upstream is
   missing, the branches have diverged, or the update fails.
2. Identify branches merged into the fetched upstream `main`: either their tip
   is an ancestor of it, or a merged PR targeting that `main` confirms the
   exact branch tip (including squash merges). If a squash merge cannot be
   verified, leave the branch alone. Protect `main` and every remote's default
   branch.
3. Remove clean, unlocked linked worktrees for merged branches, then delete
   merged local branches and merged branches on all remotes. Preserve dirty or
   locked worktrees and their branches, and branches checked out elsewhere.
   Never force worktree removal. Use force deletion for a local branch only
   when its exact tip is verified as squash-merged. Delete remote branches with
   a lease on the inspected tip so concurrent changes are preserved.
4. Report what was updated, removed, and skipped, with reasons.
