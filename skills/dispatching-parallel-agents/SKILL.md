---
name: dispatching-parallel-agents
description: Use when two or more tasks can be completed without sequential dependencies, shared mutable state, or overlapping edits
---

# Dispatching Parallel Agents

Parallelize only when all of these are true:

- Each task can be understood without another task's result.
- Agents will not edit the same files or mutate the same external resource.
- Completing one task is unlikely to invalidate or resolve another.

Otherwise, execute sequentially or investigate the related failures together.

## Dispatch Contract

Assign one independent problem domain per agent. Each prompt must contain:

1. Scope: the exact file, subsystem, or failure set
2. Goal: the observable result required
3. Context: errors, requirements, and relevant interfaces not discoverable locally
4. Constraints: files or behavior that must not change
5. Verification: commands or evidence expected
6. Return contract: root cause, changes, tests, and unresolved concerns

Dispatch independent agents in the same orchestration step so they run concurrently.

## Integration

After all agents return:

1. Inspect each result and its changes.
2. Check for overlapping edits and incompatible assumptions.
3. Resolve conflicts deliberately.
4. Run the combined relevant test suite or verification.

An agent's success report is an input to integration, not proof that the combined result works.
