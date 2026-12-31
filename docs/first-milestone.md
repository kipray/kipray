# Find a definition from a nested folder

**Proposal** · [Kipray](../README.md)

A developer working several directories deep should be able to ask where a function is defined without switching to the repository root. The desktop app and CLI should agree on the answer.

## Example

In a test worktree, put the following code in `src/date.ts`.

```ts
export function formatDate(date: Date) {
  return date.toISOString()
}
```

Import the function in `apps/web/src/calendar.ts` and call it there. Start each client in `apps/web/src` and ask “Where is `formatDate` defined?”

The expected location is **`src/date.ts:1`**. Neither the import nor the call is a definition.

## Acceptance criteria

- [ ] The CLI returns the path relative to the worktree root and a one-based line number.
- [ ] The desktop app opens the same file at the same line when the user selects the result.
- [ ] The result stays the same in a linked Git worktree.
- [ ] If a second file defines the same name, both clients show both definitions.
- [ ] If the name is absent, the answer reports no match and includes no invented location.
- [ ] Neither client changes the contents of the worktree.

## Scope

Start with named TypeScript function declarations in the active worktree. Exclude dependencies, generated output, cross-language resolution, and edits from this proposal.

[Architecture](../ARCHITECTURE.md) · [Shared core decision](adr/0001-shared-agent-core.md)
