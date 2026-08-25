# Contributing

## Work Tracking

Every feature, bug fix, infrastructure change, dependency change, and nontrivial refactor starts with a GitHub issue. Typo-only documentation corrections are exempt.

The issue is the source of truth for scope and acceptance criteria. Keep implementation within that scope. Create a follow-up issue for work that has a separate outcome.

## Workflow

1. Create or select a ready GitHub issue.
2. Assign it to the appropriate milestone.
3. Create a branch named `issue/<number>-short-description`.
4. Implement one coherent outcome using the standards in [docs/development.md](docs/development.md).
5. Open a pull request with `Closes #<number>`.
6. Describe behavior changes, verification, and known limitations in the pull request.
7. Merge only after applicable checks pass.

Keep `main` deployable. Do not push feature work directly to `main`.

## Pull Requests

Prefer one coherent issue per pull request. Use an imperative or Conventional Commit-style squash-merge title. Include migrations, generated contracts, and documentation when they are affected by the change.

## Architecture Decisions

Follow the [ADR guide](docs/adr/README.md) for decisions that need a durable record.
