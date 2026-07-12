---
name: test-driven-development
description: Use when changing executable behavior where automated testing is practical
---

# Test-Driven Development

For each behavior change:

1. Write the smallest test that describes the required observable behavior.
2. Run it and confirm it fails because the behavior is absent, not because of a test error.
3. Implement only what is needed to pass.
4. Run the focused test and the relevant regression suite.
5. Refactor only while the tests remain green.

A test that passes before the implementation does not establish a TDD cycle. For a bug fix, the failing test must reproduce the reported symptom.

Tests should cover one behavior, use a descriptive name, and exercise real code where practical. When introducing mocks or test-only utilities, read `testing-anti-patterns.md`.

Generated code, disposable prototypes, configuration-only changes, or environments without a practical automated test path may use another verification method. State the reason and the evidence used instead of adding a low-value test.
