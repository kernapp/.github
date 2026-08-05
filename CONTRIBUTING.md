# Contributing to kernapp

kern is currently developed by a small private team. Contributions should be
organized through GitHub Issues and focused pull requests.

## Workflow

1. Create or select an issue.
2. Clarify the outcome and acceptance criteria.
3. Set the Project fields.
4. Create a short-lived branch from `main`.
5. Implement the smallest complete change.
6. Add tests, migrations, evaluations, and documentation where required.
7. Open a pull request and link the issue.
8. Merge only after review and successful checks.

## Branch naming

- `feat/<short-name>`
- `fix/<short-name>`
- `task/<short-name>`
- `docs/<short-name>`
- `research/<short-name>`

## Commit and pull request principles

- Keep unrelated changes separate.
- Do not introduce a service, dependency, or persistence mechanism without a
  documented reason.
- Database schema changes require migrations.
- Memory-behavior changes require evaluations.
- Never commit secrets, production exports, real chat histories, or Vault data.
- Update the relevant documentation in the same pull request.

Repository-specific rules in `AGENTS.md`, `CLAUDE.md`, and architecture
documents take precedence for the main product repository.
