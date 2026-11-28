# Go PostgreSQL evaluations

Use the [shared evaluation steps](../../../README.md#skill-evaluations) with the [database cases](evals.json). Run SQL, transaction, and migration checks on a disposable PostgreSQL instance when the case requires one. For migration cases, use the project's migration command.

Cases 1–35 cover database access, pools, monitoring, and migrations. Cases 36–37 check new UUIDs and existing ID contracts. Case 38 also checks repository names and whether atomic writes keep driver types out of the application contract.
