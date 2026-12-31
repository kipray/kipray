# ADR 0001 · Share the agent core across clients

**Status** · Accepted for the initial design

## Context

A developer can ask the same question in the terminal and on desktop. If the clients resolve worktrees or rank evidence independently, they can disagree about which files contain the answer. Those differences are especially hard to diagnose in nested folders and linked worktrees.

## Decision

Keep workspace resolution and evidence gathering in one agent core. Pass in the starting context explicitly. Return structured results that either client can present without parsing the other client’s output.

For a definition lookup, a result includes the path relative to the active worktree and the one-based source line. The terminal formats the pair for text output. The desktop app opens the selected location.

## Alternatives considered

- **Separate implementations** let each client move independently but duplicate workspace rules and their edge cases.
- **Parse the CLI output on desktop** reuses the lookup but couples navigation to text formatting and localization.

## Consequences

Test the meaning of a result once in the core, then verify both presentations using the [same example](../first-milestone.md). A result format change must account for both clients.

This decision leaves room for an embedded core or a separate process. Revisit that choice when the first end-to-end implementation provides evidence about startup cost and isolation.

[Architecture](../../ARCHITECTURE.md)
