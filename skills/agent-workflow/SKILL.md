---
name: agent-workflow
description: Use when making, fixing, or reviewing one code change in an application, such as one plan part or one bug fix, and when work keeps coming back with defects. Not for planning a whole project.
---

# Deliver one change

This skill covers one change from start to report. For the whole project pipeline (spec, plan, build, review, docs), use the dev-harness skill when it is available. Inside a dev-harness build or review thread, follow this skill for the change itself.

## Steps

1. **Read.** Read the project's AGENTS.md, README, and the docs they link. In a dev-harness project, also read docs/PRODUCT.md, the feature's SPEC.md, and your part in its PLAN.md under docs/features/<feature>/. Check Git state before you edit. Check facts from memory against the code or the running system.
2. **Define done.** Write the expected behavior and how you will check it. A plan part's "Done when" list is this definition. If something is unclear, state a reasonable assumption and continue. Ask only when a product decision is missing or the spec looks wrong. Do not change the spec on your own.
3. **Decide.** Choose technical details yourself. For taste or unclear product behavior, show a small preview or options with a recommendation before you build everything.
4. **Build small.** Add behavior or storage only for a current requirement. Write tests first when the project allows it. Cover non-trivial logic, edge cases, and failures with deterministic tests.
5. **Check through the real entry point.** Run the command, route, binary, or UI that users use, and check that it gives the expected result. A unit test alone does not prove this. If the check needs the user's machine, accounts, or secrets, give exact copy-paste commands and mark the check as not verified.
6. **Review your diff.** Check scope, file layout, test placement, and project style. Remove unrelated edits you made. Keep the user's work.
7. **Report.** Use the report shape below.

## Report shape

- **Changed:** the behavior that changed, in one or two lines.
- **Files:** the main files.
- **Checks:** each command or entry point you ran, with its result.
- **Not verified:** each check you could not run, and why. Write "none" if there are none.

## Other skills

- Use the language skills for the stack, for example go-testing or go-code-style.
- For a risky architecture decision, get an independent review when it is available and allowed. Give the reviewer the problem and the source, not your conclusion. Check each finding yourself.
- After the user accepts or abandons a substantial task, use [retro](../retro/SKILL.md). In a dev-harness project, the docs thread runs the retro after the merge.
