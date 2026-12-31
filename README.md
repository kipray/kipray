<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kipray/.github/main/assets/wordmark-dark-bg.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kipray/.github/main/assets/wordmark.svg">
  <img width="182" alt="Kipray" src="https://raw.githubusercontent.com/kipray/.github/main/assets/wordmark.svg">
</picture>

A coding agent for the desktop and terminal. Both clients will use the same agent core.

**Project status** · We’re designing the agent on `canary`. The agent has no runnable build yet.

## Proposed first milestone

Start in a nested folder and ask **“Where is `formatDate` defined?”** Both clients should return the same file and line number without changing any files.

[Read the acceptance criteria](docs/first-milestone.md)

## Planned architecture

| Component | Responsibility |
| --- | --- |
| Agent core | Find the active worktree, search its files and return source locations. |
| Terminal | Print each match as a path and line number. |
| Desktop | Open the selected match in context. |

[Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [License](LICENSE)
