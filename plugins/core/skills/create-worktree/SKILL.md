---
name: create-worktree
description: Create a Git worktree for a task or branch, including requests to start work in a separate checkout.
---

# Create worktree

1. Resolve the requested repository with `git rev-parse --show-toplevel` and inspect
   `git worktree list --porcelain`. Use the requested branch name or derive a
   short branch name from the task. If that branch is already checked out in a
   usable worktree, reuse its path. If the request explicitly requires a fresh
   checkout and the branch is occupied, resolve the branch or path conflict
   before proceeding.
2. Follow repository worktree conventions and any branch, start point, or path
   the user specified. For a new branch where the `wt` defaults fit, use
   `wt switch -c <branch>` when the installed `wt switch --help` supports it
   and the repository has an `origin`. This command may fetch from `origin`.
3. Use Git directly for a custom start point or path, an existing branch
   without a checkout, or when the expected `wt` command or `origin` is absent.
   Honor the repository's path convention. Otherwise use a sibling directory
   named after the repository and branch, replacing branch slashes with hyphens.
   For a new branch, resolve the requested start point or the repository's
   default branch before running `git worktree add -b <branch> <path> <start-point>`.
   For an existing branch, use `git worktree add <path> <branch>` to preserve its
   commits. If a path is occupied, inspect it before choosing another path.
4. Confirm the registered path and branch with `git worktree list --porcelain`
   and run `git -C <path> status --short --branch`. Report the absolute path
   and branch, and use that path as the working directory for any requested
   follow-up work. Leave changes in the original checkout in place unless the
   user asked to carry them over.
