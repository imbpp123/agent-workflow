# Agent Workflow

Shared skills for Codex and Claude Code, plus local tools for software delivery and retros. The workflow is language-independent; additional skills cover Go. Local tools require Python 3.9+ and use the standard library.

## Skills

- `agent-workflow` — deliver one change: define done, build small, check through the real entry point, report.
- `dev-harness` — run a project with Claude as threads: grill, plan, build, review, docs with a short retro.
- `go-clean-architecture` — Go architecture and dependency boundaries.
- `go-code-style` — Go code style and readability.
- `go-concurrency` — goroutines, synchronization, channels, and tests.
- `go-observability` — logging, metrics, and tracing.
- `go-postgresql` — PostgreSQL access from Go.
- `go-testing` — Go tests and verification.
- `retro` — find why accepted or abandoned work came back, fix the cause, and record evidence.

## Install

On macOS or Linux, preview and then apply the installation:

```sh
python3 scripts/install.py --project /path/to/project
python3 scripts/install.py --project /path/to/project --apply
```

Use `--global` instead of `--project /path/to/project` for the current user. The installer links all skills under `.agents/skills` for Codex and refuses to replace existing skills. For Claude Code, add `--runtime claude`: the installer links the skills under `.claude/skills` instead. Context hooks are only for Codex. The target directory must exist. Automatic installation on Windows is not supported.

Start a new session after installation. The agent can select skills by description, or you can invoke one explicitly, for example `$retro` in Codex or `/retro` in Claude Code. Automatic selection and compliance are not guaranteed. The links point to the source skills, so edits to `SKILL.md` are available in new sessions without reinstalling.

## Project rules

Add these rules to the project's `AGENTS.md`, along with its commands and constraints:

```markdown
- Before making changes, state the expected behavior and how to check it.
- Verify the change through the command, route, binary, or UI that users actually use.
- Report what changed, which checks ran, and what remains unverified.
```

## Optional hooks

Add `--with-hooks` to the install command to add `SessionStart` and `UserPromptSubmit` handlers to `.codex/hooks.json`. The installer preserves existing handlers and refuses conflicts. Avoid enabling the hooks both globally and locally. Approve them in Codex Settings → Hooks and verify context delivery in a new session. Installed files alone do not prove that a hook ran.

The default install leaves existing hook settings alone. To switch an older install to skills only, disable the Agent Workflow handlers in Codex Settings → Hooks, or remove only the handlers with the `Agent Workflow: load shared skills` status message from the matching project or user `hooks.json`.

With hooks enabled, you can select extra skills in `.agent-workflow.json`:

```json
{
  "always": ["go-code-style", "go-clean-architecture"],
  "routes": {"go-postgresql": ["postgresql", "postgres"]}
}
```

The hook always loads `agent-workflow`, plus skills in `always` and routes matching the prompt. Routes match case-insensitive word prefixes. It does not detect Go projects or apply built-in routes. Skills must exist in this repository; invalid configuration or more than 24,000 bytes of selected context prevents delivery.

The hook searches from the working directory up to the Git boundary. At the same directory, `.agent-workflow.local.json` takes precedence over `.agent-workflow.json`.

Replace old `go-coding` and `go-architecture` configuration entries with current skill names. The installer does not remove old links.

## Journal and retro

Use the `retro` skill after substantial work is accepted or abandoned. Without this repository, for example in a cloud session, the retro writes the journal fields to the project's `docs/RETRO.md` in a dev-harness project, or to its report in other projects. A shared skill changes only after the same cause came back twice; the first time the lesson is recorded as `open`. `scripts/journal.py` stores local records in `~/.codex/agent-workflow/journal.sqlite` by default; use `AGENT_JOURNAL_DB` or `--db` to override it. Keep journal data out of Git.

```sh
python3 scripts/journal.py --db /path/to/journal.sqlite add \
  --project api --area http --task-id issue-42 --task 'Handle request timeout' \
  --rounds 1 --cause 'verification:Timeout path was not tested' \
  --change 'Added a handler timeout test' --evidence 'test or commit reference'
python3 scripts/journal.py --db /path/to/journal.sqlite list --project api
python3 scripts/journal.py --db /path/to/journal.sqlite stats --project api
```

Record one cause per return. Cause classes are `verification`, `knowledge`, `scope`, `intent`, `tooling`, and `collision`. Statistics are observations, not proof of causation; evidence references are not checked automatically.

## Development

```sh
python3 -m unittest discover -s tests -v
```

Tests use temporary directories and do not verify live hook delivery in Codex.

## Skill evaluations

Each Go skill has cases in `evals/evals.json` and case notes in `evals/README.md`. The cases are manual and have no prepared projects. To run one in the Codex app, ask `Run go-testing eval case 1 locally in this session. Do not use an API key or GitHub Actions.` Choose the skill and case number, or ask for all its cases. Model use may count against your plan.

1. Prepare a disposable project and any services listed in `setup`. Keep generated files and results outside Git.
2. Give a fresh agent the project, the original `prompt` and `setup`, the skill, and any `additional_skills` with their relevant references. Keep `expected_output` and `assertions` with the evaluator. For a comparison, use the same setup in a fresh project and session. Say which skills you left out.
3. Check the result against each assertion. For code, run the relevant commands and check failure paths. For a design task, inspect the proposed types and calls. Accept any solution that meets the task's requirements.
4. Mark each assertion as `pass`, `fail`, or `not verified`. Give evidence for each result and name any missing tool, service, or check.
