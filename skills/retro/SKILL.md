---
name: retro
description: Use when asked for a retro or after the user accepts or abandons substantial coding work. Record returns, causes, and verified changes in the local journal.
---

# Retro

1. Confirm the outcome from the conversation and source state. Count each time the user sent work back. Give one reason and one class per return. The classes are `verification`, `knowledge`, `scope`, `intent`, `tooling`, and `collision`. A change in what the user wants counts as `intent`.
2. For a repeated defect, identify which skill, test, rule, or tool should have caught it. Fix and test it within the user's scope. Add a rule only when an existing one cannot cover the case. Keep successful practices that are reusable and new.
3. Keep project facts in project docs. Put tested, portable lessons in shared skills without private names or paths. Keep the memory index small and save useful facts before removing old notes. Follow the user's authorization for shared edits, commits, pushes, publishing, and messages.
4. If the task had any returns, the journal needs a verified change and evidence of its check. If either is missing, report the retro as unfinished and skip the entry. This also applies to abandoned work.
5. Write one entry per project and stable task ID. Use `--rounds 0` with no causes when there were no returns. Use `--outcome abandoned` when the user stopped the task.

The shared repository is two levels above the resolved skill directory. From its root, run the journal command with the task's actual values.

```sh
python3 scripts/journal.py add \
  --project service --area http --task-id issue-42 --task 'Request timeout' \
  --rounds 1 --cause 'verification:Cancellation was not checked' \
  --change 'Added a cancellation test' --evidence 'TestRequestCancellation passed'
```

Report the return count, main cause, change, check, and any open work in a few lines of Russian. When reporting statistics, include the sample size and avoid claims about what caused the result.
