---
name: retro
description: Use when the user asks for a retro, or after the user accepts or abandons substantial coding work, to find why work came back and which skill, test, or rule should change.
---

# Retro

## 1. Count the returns

Confirm the outcome from the conversation and the source state. A return is each time the user, a reviewer, or CI sent the work back. When the work has a pull request, count from it: each review round with findings, each failed CI run that needed a fix, and each change the user asked for. Give each return one reason and one class:

| Class | Use when |
| --- | --- |
| `verification` | A check was missing or did not use the real entry point. |
| `knowledge` | The agent did not know or misread a fact, API, or rule. |
| `scope` | The change did too much or too little. |
| `intent` | The user wanted something else, or changed what they want. |
| `tooling` | A tool, environment, or permission failed. |
| `collision` | Other work or another agent changed the same thing. |

## 2. Fix the cause

For each return, name the skill, test, rule, or tool that should have caught it.

- **Project cause** (a missing project fact, rule, or test): fix it now and test the fix within the user's scope.
- **Shared skill cause:** change the skill only when the same cause came back at least twice, or when the user asks. Look in the journal or the project's retro log for earlier cases. The first time, write the lesson and mark it `open`. This keeps skills short.

Add a new rule only when no existing rule can cover the case. When you change a skill that has evals, add an eval case for the lesson. Keep successful practices that are new and reusable.

Put facts in the right place:

- Project facts go to project docs, project instructions, or project memory.
- Tested, portable lessons go to shared skills, without private names or paths.

Follow the user's permission for shared edits, commits, pushes, and messages. A retro alone does not allow publishing.

## 3. Record it

Each return needs a verified change with evidence of its check, or an `open` lesson for a first-time shared skill cause. If a return has neither, report the retro as unfinished and do not record it. This also applies to abandoned work.

If this repository's `scripts/journal.py` is available (the repository root is two levels above the real skill directory), write one entry per project and stable task ID. Use `--rounds 0` with no causes when there were no returns. Use `--outcome abandoned` when the user stopped the task.

```sh
python3 scripts/journal.py add \
  --project service --area http --task-id issue-42 --task 'Request timeout' \
  --rounds 1 --cause 'verification:Cancellation was not checked' \
  --change 'Added a cancellation test' --evidence 'TestRequestCancellation passed'
```

For an `open` lesson, use `--change 'open: <lesson>'` and give the pull request or message that shows the return as evidence.

If the journal is not available, for example in a cloud session or when the skill was installed without the repository:

- In a project that has `docs/RETRO.md` or uses dev-harness, add one line with the same fields to `docs/RETRO.md`.
- In other projects, put the same fields in your report and do not create a journal elsewhere.

## 4. Report

Report in a few lines, in the user's language: the return count, the main cause, the change, its check, and any open work. When you report statistics, give the sample size and do not claim what caused the result.
