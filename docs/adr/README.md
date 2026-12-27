# Architecture Decision Records

Architecture Decision Records (ADRs) preserve the context and consequences of durable technical decisions.

Create an ADR when a decision is expensive to reverse, shared across multiple parts of the system, security, privacy, or cost sensitive, likely to be questioned later, or a deliberate deviation from documented architecture.

Do not create ADRs for routine implementation details or easily reversible library choices.

Create new records as `docs/adr/NNNN-short-title.md`, using [template.md](template.md). Number records sequentially with four digits. ADRs are immutable after acceptance; supersede an earlier decision with a new ADR rather than rewriting history.

## Accepted Decisions

- [ADR 0001: Adopt A Mobile-First Modular Monolith](0001-adopt-mobile-first-modular-monolith.md) — ADR 0002 supersedes the worker and image storage requirements for v0.1.
- [ADR 0002: Build Venue Catalogues From Reviews](0002-build-venue-catalogues-from-reviews.md)
