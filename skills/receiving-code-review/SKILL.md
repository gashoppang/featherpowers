---
name: receiving-code-review
description: Use when evaluating code review feedback before deciding whether and how to implement it
---

# Receiving Code Review

For each review item:

1. Restate the technical requirement or ask for clarification.
2. Verify it against the current code, tests, supported platforms, and prior user decisions.
3. Decide whether it is correct and in scope for this codebase.
4. Implement one accepted item at a time and run its covering verification.

Clarify all interdependent or ambiguous items before making partial changes.

Feedback from the user is authoritative once its intended scope is clear. Feedback from an external reviewer is a technical claim to verify. If it conflicts with a prior user decision or changes the architecture, present the conflict to the user.

Push back when a suggestion breaks supported behavior, assumes unavailable context, adds an unused feature, or is incorrect for the stack. Cite code, tests, requirements, or compatibility evidence.

For multi-item feedback, handle security and blocking correctness issues first, followed by simple isolated fixes and then broader refactors. Verify each change and check for regressions.

When replying to an inline GitHub review comment, use its existing thread rather than a new top-level PR comment.
