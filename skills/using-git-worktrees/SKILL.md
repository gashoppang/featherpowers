---
name: using-git-worktrees
description: Use before implementation when changes should be isolated from the current checkout or when executing an implementation plan
---

# Using Git Worktrees

Detect existing isolation first, prefer the platform's native workspace mechanism, and use Git worktrees only as a fallback.

## 1. Detect the Environment

Inspect:

```bash
git rev-parse --git-dir
git rev-parse --git-common-dir
git branch --show-current
git rev-parse --show-superproject-working-tree
```

If the Git directory differs from the common directory and the checkout is not a submodule, it is already a linked worktree. Do not create another one. Record whether it has a named branch or detached HEAD and continue with project setup.

If it is a normal checkout and the user has not already expressed a preference, ask before creating an isolated worktree. If declined, work in place.

## 2. Create Isolation

Use a platform-native worktree or workspace tool when available. It owns placement, branch creation, and cleanup.

Otherwise use a Git worktree:

1. Honor an explicit directory preference.
2. Otherwise use an existing `.worktrees/`, then `worktrees/`, or default to `.worktrees/` at the project root.
3. For a project-local directory, verify it is ignored with `git check-ignore`. If not, add the selected directory to `.gitignore` and commit that change before creating the worktree.
4. Create the feature branch and worktree with `git worktree add <path> -b <branch>`.

If worktree creation is blocked by the environment, report the limitation and continue in the current checkout only when doing so is safe and within user instructions.

## 3. Prepare the Project

Run the setup implied by project files, such as dependency installation or build preparation. Do not assume one package manager when the repository indicates another.

## 4. Verify the Baseline

Run the relevant test suite before implementation. If it fails, report the exact failures and ask whether to investigate or proceed with a known failing baseline.

Report the workspace path, branch state, setup performed, and baseline result.
