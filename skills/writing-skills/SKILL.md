---
name: writing-skills
description: Use when creating, editing, or validating a reusable agent skill before deployment
---

# Writing Skills

A skill should add reusable knowledge or a non-obvious workflow that the provider's base instructions are unlikely to supply. Do not restate general capabilities, conversational behavior, or mechanical constraints better enforced by tools.

## When a Skill Is Appropriate

Create a skill when the guidance:

- Applies across projects
- Requires judgment or a specialized procedure
- Has identifiable failure modes without the guidance
- Is likely to be reused

Use repository instructions for project conventions, tool validation for mechanical constraints, and authoritative external documentation for ordinary reference material.

## Structure

```text
skills/<skill-name>/
  SKILL.md
  supporting files only when needed
```

Frontmatter requires:

```yaml
---
name: lowercase-hyphenated-name
description: Use when [observable triggering conditions]
---
```

The description is a router. Describe when to load the skill, not its workflow. Include concrete symptoms and searchable terminology, remain technology-neutral unless the skill is technology-specific, and keep it concise.

The body should contain only what changes task performance:

1. Purpose or core insight
2. Applicability and exclusions when not obvious from the trigger
3. Procedure, decision contract, or reference
4. Required inputs and outputs
5. Non-obvious failure conditions
6. Links to supporting tools or heavy references

Prefer a positive output contract over a list of prohibitions when the problem is output shape. Use explicit required fields when agents omit elements. Use conditionals tied to observable predicates when behavior varies by situation. Reserve prohibition and counterexample language for a demonstrated rule-avoidance failure.

## Keep Skills Lightweight

- Remove guidance already supplied by the provider or repository instructions.
- State a rule once; do not repeat it as an overview, flowchart, checklist, red flags, and conclusion.
- Use a flowchart only for a non-obvious branch or loop.
- Keep one example only when exact syntax or output shape is otherwise ambiguous.
- Move reusable scripts and references longer than the core workflow into separate files.
- Cross-reference another skill by name instead of duplicating its procedure.

Suggested targets are under 150 words for a frequently loaded routing skill and under 500 words for most task skills. Exceed them only when the task-specific contract requires it.

## Validate Behavior

Test the smallest guidance capable of correcting an observed failure:

1. Define a realistic task where the missing guidance matters.
2. Run a no-guidance control. If the expected failure does not occur, reconsider whether a skill is necessary.
3. Add the minimum instruction addressing the observed failure.
4. Run the same task in fresh contexts and inspect the actual outputs.
5. Tighten ambiguous wording or close a demonstrated loophole without adding hypothetical policy.

Use multiple repetitions when wording reliability matters; five is a useful minimum for comparing variants. Read samples rather than relying only on automated string matches, and treat high variance as evidence that the instruction is not sufficiently precise.

Choose validation by skill type:

| Skill type | Validation |
|---|---|
| Discipline | Pressure scenarios that tempt the known violation |
| Technique | Application, variation, and missing-information cases |
| Pattern | Recognition, application, and counterexamples |
| Reference | Retrieval, application, and coverage cases |

## Review Checklist

- The trigger describes when to load the skill without summarizing the workflow.
- Every section contains task-specific value.
- Required inputs, outputs, branches, and stop conditions are explicit.
- Examples and supporting files are necessary rather than illustrative repetition.
- The skill corrects a demonstrated failure in fresh-context validation.
- Names, references, scripts, and paths resolve.

See `testing-skills-with-subagents.md` for extended evaluation techniques and `anthropic-best-practices.md` for complementary authoring guidance.
