# Go Clean Architecture evaluations

Use the [shared evaluation steps](../../../README.md#skill-evaluations) with the [architecture cases](evals.json). Check import direction, behavior on failure, and how the entry point connects dependencies.

| Case | Main checks |
| --- | --- |
| 1 | HTTP and CLI share a business rule. Cancellation stays safe during shipping. |
| 2 | Domain pricing rules use data from an external service. |
| 3 | An order and its audit record use one transaction. |
| 4 | Payment retries handle an unknown result. |
| 5 | Public responses distinguish missing data from a technical failure. |
| 6–7 | Check wiring, caller-owned interfaces, and direct use of data types. Leave dependency choices open in the prompt. |
| 8 | SQL types and row handling stay inside the storage adapter. |
| 9 | A small fix keeps the project's current architecture. |

[PostgreSQL case 38](../../go-postgresql/evals/evals.json) also checks repository boundaries.
