# Contributing to Kipray

Development takes place on `canary`. Start with the [architecture](ARCHITECTURE.md) and [proposed first milestone](docs/first-milestone.md). The current tree contains design documents. There is no application build or test command yet.

## Making a change

1. Branch from the latest `canary` and keep the change focused on one outcome.
2. Explain the behavior with a concrete example. If it affects the shared core, describe what both clients should observe.
3. Update the relevant design document or acceptance criteria in the same change. Record a durable design decision in `docs/adr/` using the next number, a short title, its status, the alternatives, and the trade-offs.
4. Open a pull request against `canary`. Include the result, verification, and any remaining uncertainty.

## Verification

- Run `git diff --check` for working changes and `git diff --cached --check` for staged changes.
- Open each changed relative link. Preview diagrams, tables, and the README in GitHub’s light and dark themes where relevant.
- Check that a proposed feature reads as a proposal. When you add runnable code, document how to exercise it and add a test for an observable result.

Use English for repository documentation. Keep examples synthetic and follow the [security policy](SECURITY.md) for sensitive material.

[Community guidelines](https://github.com/kipray/.github/blob/main/CODE_OF_CONDUCT.md)
