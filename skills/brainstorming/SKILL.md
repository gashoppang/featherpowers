---
name: brainstorming
description: Use before designing a new feature, component, product, or behavior change when requirements or approach are not yet approved
---

# Brainstorming Ideas Into Designs

Turn an idea into an approved, implementation-ready design. Do not implement until the user approves the design.

## Process

1. Inspect relevant project files, documentation, and recent changes.
2. Check whether the request contains multiple independent subsystems. If so, define their boundaries and select the first independently deliverable subsystem.
3. Ask one question at a time until purpose, constraints, and success criteria are clear. Prefer concise choices when they make the decision easier.
4. Present two or three viable approaches, leading with the recommendation and its trade-offs.
5. Present the design in sections appropriate to its complexity. Cover architecture, responsibilities, interfaces or data flow, error handling, and testing. Resolve feedback before proceeding.
6. Write the approved design to `docs/featherpowers/specs/YYYY-MM-DD-<topic>-design.md`, unless the user specifies another location.
7. Review the written spec for placeholders, contradictions, ambiguous requirements, and excessive scope. Correct issues inline.
8. Ask the user to review the written spec. Apply requested changes and repeat the review until approved.
9. Invoke `featherpowers:writing-plans`.

Design only changes that serve the requested goal. In an existing codebase, preserve established patterns unless a targeted improvement is necessary for the feature.

## Visual Companion

When a decision is materially easier to understand visually, offer the visual companion at that point rather than at the start. Use it for mockups, layouts, and diagrams; keep conceptual and requirements questions in text. If accepted, read `visual-companion.md` before using it.
