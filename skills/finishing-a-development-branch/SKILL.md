---
name: finishing-a-development-branch
description: Use after implementation and review are complete when deciding whether to merge, open a pull request, preserve, or discard the branch
---

# Finishing a Development Branch

## 1. Verify

Run the complete relevant test suite. If it fails, report the failures and stop; do not offer merge or pull-request actions.

## 2. Detect Workspace State

Compare `git rev-parse --git-dir` with `git rev-parse --git-common-dir`, and inspect `git branch --show-current`.

- Normal checkout or named-branch worktree: offer the standard menu.
- Detached HEAD in an externally managed workspace: omit local merge.

Determine the base branch using the merge-base with the likely base, or confirm it with the user when uncertain.

## 3. Present the Applicable Menu

For a normal checkout or named branch:

1. Merge into the base branch locally
2. Push and create a pull request
3. Keep the branch and workspace as-is
4. Discard the branch and worktree

For detached HEAD:

1. Push as a new branch and create a pull request
2. Keep the workspace as-is
3. Discard the work

## 4. Execute the Choice

### Local merge

Move to the main checkout, update the base branch, merge the feature branch, and run the tests on the merged result. Only after a successful merge and verification may the owned worktree and feature branch be removed.

### Pull request

Push the named branch and create the pull request. Preserve the worktree for review changes.

For detached HEAD, create an authorized branch before pushing. If the host environment manages branch creation, use its native controls.

### Keep

Report the branch and workspace path without cleanup.

### Discard

Show the branch, commits, and workspace that will be deleted. Require the user to type exactly `discard` before deleting anything.

## 5. Cleanup Ownership

Clean up only after local merge or confirmed discard.

- A normal checkout has no worktree to remove.
- A worktree under the repository's `.worktrees/` or `worktrees/` directory is Featherpowers-owned. Change to the main checkout, run `git worktree remove`, then `git worktree prune`.
- Any other worktree is host-owned. Use a native exit mechanism if available; otherwise leave it intact.

Never remove a worktree from inside that worktree, delete a branch before its worktree is removed, or force-push without explicit authorization.
