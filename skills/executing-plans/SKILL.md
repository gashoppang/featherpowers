---
name: executing-plans
description: Use when executing a written implementation plan directly in the current session without task-specific subagents
---

# Executing Plans

If task-specific subagents are available and the plan tasks are sufficiently independent, prefer `featherpowers:subagent-driven-development`.

## Process

1. Read the complete plan and its global constraints.
2. Check for contradictions, missing dependencies, ambiguous instructions, and invalid verification steps. Resolve blocking issues with the user before implementation.
3. Create one tracked item per plan task.
4. For each task, mark it in progress, follow its contract, run the specified verification, and mark it complete only after the expected result is observed.
5. After all tasks pass their verification, invoke `featherpowers:finishing-a-development-branch`.

Stop and request direction when a required dependency is unavailable, an instruction is genuinely ambiguous, the plan's approach is invalid, or verification repeatedly fails. If the plan changes materially, return to the plan review before continuing.

Use `featherpowers:using-git-worktrees` before implementation when isolated workspace setup is required.
