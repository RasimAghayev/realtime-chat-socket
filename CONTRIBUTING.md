# Contributing

Thank you for considering contributing to this project!

## Report a Bug

Open an issue describing the expected vs. actual behavior, steps to reproduce,
and the environment (language version, platform, relevant dependencies).

## Request a Feature

Open an issue with the use case and why it belongs in this project. Discuss
before opening a pull request.

## Pull Request Workflow

1. Create a branch named `phase-<n>/<topic>` (for example `phase-1/docs-api`).
2. Make your change. Keep commits scoped to a single concern.
3. Commit with conventional commits (e.g. `docs: ...`, `feat: ...`, `fix: ...`).
4. Rebase onto `main` before merging (rebase-merge; avoid merge commits).
5. Delete the feature branch after it is merged.

## Coding Standards

- Follow the project's existing code style and patterns (ESLint configured).
- Run linting tools before pushing: `npm run lint`
- Keep changes focused; avoid committing commented-out code or dead weight.
- Update documentation when changing user-facing behavior.
- Use ESM modules (import/export) over CommonJS.

## Testing

- Run the test suite locally before submitting a PR: `npm test`
- Add tests for new functionality.
- Ensure all existing tests pass.
- Maintain or improve test coverage.

## Commit Authorship

No AI attribution in commits. Do not add `Co-Authored-By` or `Claude-Session`
trailers.

## Development Setup

```bash
# Fork and clone the repository
git clone https://github.com/YOUR_USERNAME/realtime-chat-socket.git
cd realtime-chat-socket

# Install dependencies
npm install

# Run tests
npm test

# Run linting
npm run lint
```