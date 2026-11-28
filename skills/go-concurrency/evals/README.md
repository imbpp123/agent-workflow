# Go concurrency evaluations

Use the [shared evaluation steps](../../../README.md#skill-evaluations) with the [concurrency cases](evals.json). Control blocking with explicit signals and bound the wait for each worker to exit. Run the affected packages with the race detector on a supported platform.

Case 7 also uses `go-testing`. Observe the blocked worker's exit after cancellation. The [lifecycle testing guide](../references/lifecycle-testing.md) explains how to check shutdown.
