---
name: verification-before-completion
description: Use immediately before reporting that work is complete, fixed, passing, or ready to commit, push, or merge
---

# Verification Before Completion

Before making a completion claim:

1. Identify the command or inspection that directly proves the claim.
2. Run the complete verification now.
3. Check its exit code, failure count, and relevant output.
4. Report the observed result, including failures or limitations.

Evidence must match the claim:

| Claim | Required evidence |
|---|---|
| Tests pass | Current full relevant test run reports zero failures. |
| Build succeeds | Current build command exits successfully. |
| Bug is fixed | The original reproduction now passes. |
| Regression test is valid | It fails without the fix and passes with it. |
| Requirements are met | Every requirement is checked against the implementation. |
| Delegated work is complete | Its diff is inspected and verification is run independently. |

An earlier run, partial check, linter result, visual impression, or subagent report does not prove a broader claim.
