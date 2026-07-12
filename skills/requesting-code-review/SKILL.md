---
name: requesting-code-review
description: Use after a plan task, major feature, or complex fix and before merging when an independent review is needed
---

# Requesting Code Review

Use `code-reviewer.md` with a precise review range and requirements.

Provide the reviewer:

- A concise description of the completed work
- The applicable plan, task brief, or requirements
- The exact base and head commits
- Project-wide constraints relevant to the change
- A review package or diff containing the complete range

Use the recorded task base or branch merge-base. Do not assume `HEAD~1` covers work that may contain multiple commits.

Act on findings by severity:

- Critical: fix immediately and re-review
- Important: fix before continuing or merging and re-review
- Minor: record for final triage

If a finding appears incorrect, check the code, requirements, supported environments, and tests. Respond with technical evidence or request clarification rather than accepting or rejecting it by default.

In `featherpowers:subagent-driven-development`, review every task and perform a separate whole-branch review at the end.
