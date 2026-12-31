# Kipray architecture

Kipray will have two clients, a desktop app and a CLI, backed by one agent core. This document describes the planned design. The repository currently contains the design and an [acceptance scenario](docs/first-milestone.md).

## What belongs where

The core owns the meaning of a request and the evidence behind each answer. Clients own how users ask questions and inspect the results.

| Concern | Owner | Example |
| --- | --- | --- |
| Starting context | Client | The terminal’s working directory or the folder selected on desktop |
| Worktree selection | Core | Resolve the closest worktree containing the starting directory |
| Finding evidence | Core | Distinguish a function declaration from imports and calls |
| Presenting results | Client | Print a source location or open the file at the matching line |

## A lookup from start to finish

For the [proposed first milestone](docs/first-milestone.md), a user starts in `apps/web/src` and asks where `formatDate` is defined.

1. The client passes the question and the starting directory to the core.
2. The core locates the active worktree and checks whether the search is within the allowed workspace. Finding a Git marker alone grants no access.
3. The core searches for definitions and returns a worktree-relative path and a one-based line number for each match.
4. The CLI prints the locations. The desktop app lets the user select a location and inspect the corresponding source.

For the example fixture, both clients should resolve the same location, `src/date.ts:1`. The lookup leaves the worktree unchanged.

## Failure cases

- **No worktree** — Report the missing context. Do not silently search the home directory.
- **Several definitions** — Return every matching location so the user can choose.
- **No definition** — Report an empty result after a successful search.
- **Incomplete search** — Explain what could not be read. A partial search cannot establish that a definition is absent.

## Decisions

[ADR 0001 · Share the agent core across clients](docs/adr/0001-shared-agent-core.md) records the main boundary. The implementation language, process model, and transport remain open.
