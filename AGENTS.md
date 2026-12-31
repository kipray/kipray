# Working in Kipray

This public repository documents the design of Kipray, a coding agent for the desktop and terminal. Development targets `canary`.

## Before editing

- Read [the architecture](ARCHITECTURE.md) and the [shared core decision](docs/adr/0001-shared-agent-core.md) before changing client or core responsibilities.
- Treat [the first milestone](docs/first-milestone.md) as a proposal. Keep planned behavior distinct from shipped features.
- Keep changes within this repository unless the task explicitly includes another one.

## While editing

- Write documentation in English. Use synthetic examples and worktree-relative paths.
- Keep lookup behavior in the shared core and presentation in each client. When a result changes, update both client expectations and the shared example.
- Preserve existing user changes. Never include credentials, private prompts, local paths, or user source files in examples, logs, or fixtures.

## Before handoff

Follow the [verification steps](CONTRIBUTING.md#verification). Report the checks performed and any behavior you could not exercise. No application test suite exists yet.
