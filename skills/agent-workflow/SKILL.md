---
name: agent-workflow
description: Use for application changes and repeated delivery failures. Define the expected behavior and check it through the user's entry point.
---

# Task delivery

1. Read the project's AGENTS.md, README, CONTRIBUTING, and relevant linked docs. Check Git state before editing. Verify facts from memory against the source or running system.
2. State the expected behavior and a way to check it. Use a reasonable stated assumption when possible. Ask only when intent or a missing decision blocks useful work.
3. Choose technical details yourself. For taste or ambiguous product behavior, show a small preview or options with a recommendation before building the full result.
4. Add behavior or storage only for a current requirement. Make the smallest change that meets it. Cover non-trivial logic, edge cases, and failures with deterministic unit tests.
5. Exercise the changed behavior through the command, route, binary, or UI the user uses. Check that this entry point produces the expected result.
6. After running checks, review the diff for scope, file layout, test placement, and project style rules. Remove unrelated edits you introduced. Preserve the user's work.
7. Report changed behavior, files, checks, and results. Name any behavior you could not verify and explain why.

Use relevant specialist skills for the language and work when available.
For a risky architecture decision, get an independent review when available and authorized. Give the reviewer the problem and source. Check each finding yourself.

Use [retro](../retro/SKILL.md) after the user accepts or abandons a substantial task.
