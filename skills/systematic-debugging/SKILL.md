---
name: systematic-debugging
description: Use when investigating a bug, test failure, performance problem, build failure, or other unexpected technical behavior before proposing a fix
---

# Systematic Debugging

Identify the root cause before changing behavior.

## 1. Establish Evidence

- Read the complete error and record relevant paths, lines, codes, and warnings.
- Reproduce the issue with exact steps. If it is intermittent, gather data rather than guessing.
- Inspect recent code, dependency, configuration, and environment changes.
- In a multi-component system, capture the input, output, configuration, and state at each boundary. Run once to locate the failing boundary before investigating inside it.
- For a bad value deep in a call stack, trace callers backward until the first incorrect source. See `root-cause-tracing.md`.

## 2. Compare Patterns

Find the closest working example in the same codebase or authoritative reference. List relevant differences and dependencies without dismissing small differences prematurely.

## 3. Test One Hypothesis

State one falsifiable hypothesis: “X is the root cause because Y.” Test it with the smallest change or diagnostic that varies one factor. If disproved, restore the experiment and form a new hypothesis instead of stacking changes.

## 4. Implement and Verify

Create the smallest automated reproduction, or a focused script when no framework exists. Use `featherpowers:test-driven-development` for a behavior-changing fix. Apply one root-cause fix, then verify the reproduction, relevant regression tests, and original symptom.

If three independent fix hypotheses fail, stop adding patches and discuss whether shared state, coupling, or the architecture is the actual problem.

If evidence shows the cause is external, environmental, or timing-dependent, document what was checked, implement appropriate handling, and add enough logging or monitoring to investigate a recurrence.

Supporting techniques:

- `defense-in-depth.md`
- `condition-based-waiting.md`
- `root-cause-tracing.md`
