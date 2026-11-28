# Go testing evaluations

Use the [shared evaluation steps](../../../README.md#skill-evaluations) with the [Go testing cases](evals.json). Check commands in each affected module and use the project's Go and Testify versions. Run integration cases with the service in the setup.

- [Concurrency case 7](../../go-concurrency/evals/evals.json) checks that a blocked worker exits. See the [lifecycle testing guide](../../go-concurrency/references/lifecycle-testing.md).
- [Code style case 25](../../go-code-style/evals/evals.json) checks that focused tests move with their source and shared helpers stay with their users.
