---
name: writing-plans
description: Use when an approved specification must be converted into a multi-step implementation plan before coding
---

# Writing Plans

Create an implementation plan that another agent can execute without reconstructing missing requirements. Save it to `docs/featherpowers/plans/YYYY-MM-DD-<feature-name>.md` unless the user specifies another location.

If the specification contains independently deliverable subsystems, produce a separate plan for each one.

## Plan Header

```markdown
# [Feature Name] Implementation Plan

> Implementation: use `featherpowers:subagent-driven-development` or `featherpowers:executing-plans`.

**Goal:** [one sentence]
**Architecture:** [key approach and boundaries]
**Tech Stack:** [relevant technologies]

## Global Constraints
[Exact project-wide versions, dependency limits, naming rules, copy, and platform requirements]
```

## Task Contract

Each task must be an independently testable deliverable and include:

```markdown
### Task N: [Deliverable]

**Files:**
- Create: `exact/path`
- Modify: `exact/path`
- Test: `exact/path`

**Interfaces:**
- Consumes: [existing signatures or artifacts]
- Produces: [exact names, parameters, return types, or artifacts]

**Behavior:**
- [observable requirement]

**Test cases:**
- [case and expected result]

**Verification:**
- Run: `[exact command]`
- Expect: `[observable success condition]`
```

Include code only when a non-obvious snippet, exact signature, schema, or migration is required to remove ambiguity. Do not duplicate the full implementation in the plan.

Do not use placeholders such as `TBD`, vague instructions such as “handle edge cases,” references to undefined interfaces, or “same as Task N.”

## Self-Review

Before handoff:

1. Map every specification requirement to a task.
2. Check that paths, names, types, and interfaces are consistent across tasks.
3. Remove placeholders and implementation details that do not constrain behavior.
4. Confirm every task has a focused verification command and success condition.

After saving the plan, ask whether to execute it with `featherpowers:subagent-driven-development` or `featherpowers:executing-plans`.
