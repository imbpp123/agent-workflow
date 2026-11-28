# Go code style evaluations

Use the [shared evaluation steps](../../../README.md#skill-evaluations) with the [style cases](evals.json). Check changed Go files with the project's formatter. For version-specific rules, use the Go version or module language version in the case.

For naming tasks, read the declarations and call sites together. In case 25, inspect where the controller, private helpers, and focused tests moved. Run the HTTP tests and check the diff for unrelated edits.
