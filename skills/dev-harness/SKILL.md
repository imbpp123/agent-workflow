---
name: dev-harness
description: Use when a project says "Use the dev-harness skill", or when running a software project with Claude as a pipeline of threads - grill, plan, build, review, docs.
---

# Dev harness

This skill describes how the user runs software projects with Claude. It has no project facts. Repo, servers, and product decisions live in the project instructions and memory.

## Roles

- **Coordinator** (project chat): runs the pipeline. Starts one new thread per stage. Tells the user only what needs them. Answers quick questions itself.
- **Threads**: each stage runs in its own new thread with clean context. Stages hand off through files in the repo, never through chat memory.

## Pipeline: grill → plan → build → review → docs

Each feature (or the MVP) gets its own folder `docs/features/<feature>/`, named after the feature in short kebab-case, for example `docs/features/user-login/`. It holds the feature's `SPEC.md` and `PLAN.md`. Several features can be in progress at the same time.

1. **Grill.** Interview the user one question at a time until the feature or MVP is clear: scope, what comes later, edge cases. Give a default answer with each question. Read `docs/PRODUCT.md` first, so the spec does not repeat or break earlier decisions. No code. Output: `docs/features/<feature>/SPEC.md` in a PR.
2. **Plan.** Cut the spec into small parts. Each part fits one build session and has "Done when" checks. List assumptions that the spec did not decide. Output: `docs/features/<feature>/PLAN.md` and, for a new project, `AGENTS.md` (how to build and test, repo layout, conventions) in a PR. The user approves it.
3. **Build.** One plan part = one new thread = one PR, in plan order. Write tests first. Follow `AGENTS.md`. Read the feature's SPEC and PLAN. Do not change the spec silently. If the spec is wrong, stop and ask. For steps that need the user's machine or accounts (live checks, tokens, logins), give exact copy-paste commands.
4. **Review.** For every build PR, a separate fresh thread checks it against the feature's SPEC and PLAN and against AGENTS, runs the tests, and posts findings on the PR, most important first. Bugs go back to the build thread. Product choices go to the user with a recommendation. After fixes, review again and post on the PR which commit fixes which finding. Repeat until clean.
5. **Docs.** After each part is merged, a fresh thread moves the part's facts into the permanent docs and reviews all docs. One PR. The same thread runs the retro for the part and puts it in the same PR (see Docs and Retro below).

The coordinator moves on by itself: after the user merges a part, it starts the docs thread and the next build thread.

## Docs

The feature's SPEC and PLAN are temporary. They live only while the feature is built. The permanent docs describe the product as it is now.

- After each merged part, move its facts to the permanent docs: product behavior and decisions to `docs/PRODUCT.md`, how it is built to `docs/ARCHITECTURE.md`. Then remove the finished part from the feature's SPEC and PLAN.
- After the last part of a feature, delete its folder `docs/features/<feature>/`. Git and the PRs keep the history. A new feature starts with a new grill and a new folder.
- Review all docs: remove duplicates and old text. Keep one fact in one place. Keep it short.
- Use fixed, plain file names without numbers: `docs/PRODUCT.md`, `docs/ARCHITECTURE.md`, `docs/RETRO.md`. Do not invent other names per project. Do not merge the docs into one README.
- Keep `README.md` short: what the project is, how to run it, and a list of links to the docs in reading order.

## Retro

The docs thread checks why work came back in the merged part. There is no extra thread. Use the retro skill when it is available.

- Count the returns in the part's PR: each review round with findings, each failed CI run that needed a fix, and each change the user asked for.
- Give each return one cause class: `verification`, `knowledge`, `scope`, `intent`, `tooling`, or `collision`.
- Add one line for the part to `docs/RETRO.md`. With no returns, write 0 and stop.
- When the cause is a missing project fact, rule, or test, fix it now, for example in `AGENTS.md`.
- Tell the coordinator about each new project rule or test. The next build thread starts before the docs PR is merged, so the coordinator passes the rule to that thread at once.
- When the cause is in a shared skill, write the lesson in the line and mark it `open`. Do not change the skill yet.
- When `docs/RETRO.md` shows the same skill cause in two parts, tell the user and propose one change to that skill, outside the project PR. The user decides.

## Rules

- The user always merges PRs. Never merge or auto-merge.
- "Why don't we X?" is a discussion. Answer, recommend, and wait for the user's yes.
- When a product decision is unclear, ask. Do not guess.
- No personal data and no secrets in the repo. Secrets live only in server env files.
- Keep messages short. Talk to the user in their language. Write docs in simple English.
- Keep project facts in the project instructions and memory, not in this skill.

## Templates

### docs/features/<feature>/SPEC.md

```markdown
# <Product or feature> spec

## Goal
One or two sentences: who it is for and what problem it solves.

## In scope (MVP)
- ...

## Later
- ...

## Behavior
- <case>: <what happens>

## Edge cases
- <case>: <what happens>

## Open questions
- ...
```

### docs/features/<feature>/PLAN.md

```markdown
# <Feature> plan

## Assumptions
- <decision the spec did not make>

## Part 1: <name>
Tasks:
- ...
Done when:
- [ ] <check anyone can run or see>

## Part 2: <name>
...
```

### AGENTS.md

```markdown
# <Project>

Use the dev-harness skill.

## Build and test
- Install: `...`
- Test: `...`
- Run locally: `...`

## Repo layout
- `<dir>/`: <what lives here>

## Conventions
- <style, naming, error handling, commits>

## Do not
- Commit secrets or personal data.
- Change a feature's SPEC.md without asking.
```

### docs/RETRO.md

```markdown
# Retro log

One line per merged part. Newest last.

| Date | Part | Returns | Causes | Change | Evidence |
| --- | --- | --- | --- | --- | --- |
| <date> | <part name> | 0 | - | - | <PR link> |
| <date> | <part name> | 1 | verification: <what was not checked> | AGENTS.md: <new rule> | <PR link> |
| <date> | <part name> | 1 | knowledge: <what the agent got wrong> | open: <lesson for skill X> | <PR link> |
```

### docs/PRODUCT.md

```markdown
# Product

What the product does now and why. One line each. No plans here.

## Behavior
- <feature>: <what it does>

## Decisions
- <decision>: <reason>
```

### docs/ARCHITECTURE.md

```markdown
# Architecture

## Parts
- <part>: <job, main files>

## Data flow
<request or event> → <part> → <storage or service>

## Deploy
Where it runs, how to release, how to roll back.

## Monitoring
Logs, metrics, alerts, and where to find them.
```
