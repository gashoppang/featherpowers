# Featherpowers

Featherpowers is a lightweight collection of software-development workflow skills for coding agents.

It keeps task-specific procedures, tool contracts, safety gates, and handoff formats while avoiding general prompt-engineering guidance that modern AI providers already supply at the system level.

## Included skills

- Requirements and design: `brainstorming`, `writing-plans`
- Implementation: `test-driven-development`, `executing-plans`, `subagent-driven-development`
- Diagnosis and validation: `systematic-debugging`, `verification-before-completion`
- Collaboration: `dispatching-parallel-agents`, `requesting-code-review`, `receiving-code-review`
- Git workflow: `using-git-worktrees`, `finishing-a-development-branch`
- Skill authoring and routing: `writing-skills`, `using-featherpowers`

## Design principles

- Skills contain only knowledge that materially changes task performance.
- A trigger says when to load a skill, not how to execute it.
- Rules are stated once instead of repeated as warnings, rationalization tables, and conclusions.
- Exact inputs, outputs, branches, stop conditions, and tool usage remain explicit.
- Supporting references and scripts are loaded only when needed.

## Installation

Copy this repository into a Codex-compatible plugin or skills location. The plugin manifest is located at `.codex-plugin/plugin.json`, and individual skills are under `skills/`.

## Origin and license

Featherpowers is a streamlined derivative of [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent. The original and modified work are distributed under the MIT License; see [LICENSE](LICENSE).
