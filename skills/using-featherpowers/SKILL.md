---
name: using-featherpowers
description: Use when selecting Featherpowers workflow skills for a task
---

# Using Featherpowers

Load a skill when its trigger directly matches the current task.

Apply instructions in this order:

1. User and repository instructions
2. A relevant process skill
3. Domain or implementation skills

Do not start implementation while a selected process skill has an unresolved design, diagnostic, review, or approval gate. If a skill contains a checklist, track its required items with the platform's task mechanism.

Subagents executing an already-scoped task do not load this routing skill.

Read a platform reference only when the selected workflow uses platform-specific tools:

- Codex: `references/codex-tools.md`
- Pi: `references/pi-tools.md`
- Antigravity: `references/antigravity-tools.md`
