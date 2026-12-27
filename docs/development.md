# Development Standards

## Test-Driven Development

Use behavior-focused TDD for executable product behavior:

1. Express the expected behavior in an automated test.
2. Implement the smallest change that makes it pass.
3. Refactor while retaining passing behavior.

Test public interfaces, domain rules, state transitions, authorization, validation, and failure behavior. Do not test private implementation details merely to raise coverage.

Use deterministic fakes for external services and small, synthetic fixtures for venue imports, location searches and reviews. Keep automated tests independent of live datasets. Live provider calls during verification are permitted only in explicitly documented manual benchmarks and must never run in CI.

Documentation-only changes do not require artificial automated tests.

## Definition Of Ready

An issue is ready when:

- Its intended outcome is clear.
- Its acceptance criteria are observable and testable.
- Important exclusions are stated.
- Dependencies and blockers are identified.
- Relevant cost, privacy, security, and migration implications are described.
- Open product decisions are resolved or explicitly deferred.

## Definition Of Done

A change is complete when:

- The linked issue's acceptance criteria are satisfied.
- Appropriate automated tests cover new behavior.
- Applicable quality checks pass.
- API contracts, generated clients, and migrations are current when affected.
- Relevant documentation is updated.
- No secrets or sensitive user data are committed.
- Accessibility and failure states are considered for user-facing changes.
- Cloud and runtime cost implications are documented.
- The pull request links to and closes its issue.

## Quality Gates

The remaining workspace-bootstrap issues will define executable application quality commands. Once available, changes must run the relevant formatting, static analysis, type checking, unit/integration tests, contract generation checks, and build validation before completion.

Until then, do not claim that commands, CI workflows, or deployment checks exist.

## Cost And Privacy

The initial cloud and runtime budget is hard zero. New services must have a demonstrable free-tier path that cannot create an overage charge.

Keep a diner's precise location out of URLs, logs, fixtures and issue descriptions. Use it only for the requested search. A venue's public business address is separate from the diner's position. Do not include real user data in fixtures, logs or issue descriptions.

Before importing venue data, check the release's source licences and attribution requirements. Preserve the source, external identifier, release and required notices for imported records.
