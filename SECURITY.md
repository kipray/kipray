# Security in Kipray

This repository is public. Keep vulnerability details out of issues, pull requests, and discussions.

## Reporting

Use [Kipray’s private report form](https://github.com/kipray/.github/security/advisories/new) to contact the maintainers. Include the affected commit, the potential impact, and a minimal example using synthetic data.

Do not include secrets, real user prompts, private files, or full machine paths.

## Reviewing changes

The [first milestone](docs/first-milestone.md) proposes a read-only lookup. During review, check which paths a request can reach, what data leaves the workspace, and whether a failure could expose unintended content. Use synthetic worktrees for reproduction.
