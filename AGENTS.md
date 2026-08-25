# Instructions For Coding Agents

## Before Working

- Read [VISION.md](VISION.md) and [ARCHITECTURE.md](ARCHITECTURE.md) before implementation or product and architectural work.
- Read the complete linked GitHub issue before implementation.
- Work only within the issue's stated scope and exclusions.
- Ask for clarification if acceptance criteria conflict or are materially ambiguous.
- Check the relevant [development standards](docs/development.md) and ADRs.

## Implementation

- Use behavior-focused TDD for executable behavior.
- Keep changes small and directly tied to acceptance criteria.
- Use deterministic fakes for external services in automated tests.
- Do not call live AI or paid runtime services from tests.
- Do not introduce infrastructure that can exceed the current hard-zero cloud budget.
- Record significant, durable technical decisions as ADRs when required by the ADR guide.

## Completion

- Run all relevant documented checks that exist at the time of the change.
- Report checks that could not be run and why.
- Update documentation, contracts, and migrations when the issue requires them.
- Do not create commits, push branches, or open pull requests unless explicitly requested.
