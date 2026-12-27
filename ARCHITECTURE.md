# Architecture

The [v0.1 milestone](VISION.md) is a review that another diner can find both at the venue and by searching nearby for the product. One Django application and one PostgreSQL/PostGIS database support both paths.

## What exists

**Current:** The repository contains project documentation, contribution templates and a [local PostgreSQL/PostGIS service](README.md#local-postgresqlpostgis). There is no mobile app, backend, import command, CI or deployment yet.

The following design is **accepted** for v0.1 unless marked **proposed** (under evaluation), **open** (undecided) or **deferred** (outside v0.1). [ADR 0001](docs/adr/0001-adopt-mobile-first-modular-monolith.md) establishes the mobile client and modular monolith. [ADR 0002](docs/adr/0002-build-venue-catalogues-from-reviews.md) revises the runtime and records how Menu owns venue identity.

## System context

```mermaid
flowchart LR
    Diner[Diner] -->|Find a venue or product| Menu[Menu]
    Diner -->|Publish a review after sign-in| Menu
    Staff[Staff] -->|Moderate and correct| Menu
    Places[Overture Places] -->|Selected areas, manual import| Menu
    Menu -.->|Directions on request| Maps[Google Maps]
```

Venue and product searches run against Menu's database. Directions open an external Google Maps URL for the chosen venue. Menu needs no embedded map, Google Places API or live lookup to publish or read a review.

## Runtime

```mermaid
flowchart TB
    Mobile[Expo mobile app] -->|HTTPS and JSON| API
    Staff[Staff browser] --> Admin
    File[Local Places extract] --> Import
    subgraph Backend[Django modular monolith]
        API[REST API] --> Domain[Domain modules]
        Admin[Django Admin] --> Domain
        Import[Management command] --> Domain
    end
    Domain --> DB[(PostgreSQL and PostGIS)]
```

| Component | Accepted responsibility |
| --- | --- |
| Expo, React Native, TypeScript and Expo Router | One iOS and Android app for venue selection, reviews and discovery |
| Django and Django REST Framework | Authorization, validation, business rules and a versioned API |
| Django Admin | Staff moderation, corrections and duplicate resolution |
| Django management command | Import a selected area on demand, then exit |
| PostgreSQL and PostGIS | Transactions, constraints, text matching and distance queries |

The API and Admin run in the same web process. The import uses the same backend codebase. The first review and both discovery paths work without a worker, queue, object store or separate search service.

## From a listing to a review

| Concept | Meaning |
| --- | --- |
| `VenueCandidate` | A searchable external listing with its source, external ID, release and location. Several listings may refer to one branch. |
| `Venue` | A specific business at a particular branch, with a stable Menu UUID and zero or more linked candidates. |
| `Offering` | A named dish, drink or other product at one venue. Names can be searched across venues without sharing identity. |
| `Review` | A contributor's dated feedback on one offering. |

### Find the branch

1. Staff import named [Overture Places](https://docs.overturemaps.org/guides/places/) records under `food_and_drink` for selected Italian municipalities. Exclude explicit permanent closures. Keep unknown status searchable. Confidence can help order suggestions; it cannot verify a branch or its opening status.
2. Search Menu venues and unlinked candidates together. Offer the nearest three results, more nearby results and text search by name and locality. Show each linked venue once, with its address when available. Let the diner confirm the branch.
3. If nothing fits, accept a new venue's name and address with the review. A missing external ID never blocks publication. A venue needs a known position to appear in distance results; it remains searchable by name and locality in the meantime.

### Publish and discover

1. The diner selects an existing offering at that branch or enters a new name. Browsing and drafting require no account. Publishing requires an authenticated contributor.
2. In one transaction, resolve the selected venue, create it if needed, link any selected candidate, reuse or create the offering and save the review. A retry must not duplicate the contribution. Browsing, imports and abandoned drafts create no empty venue profiles.
3. At a venue, read its reviewed offerings with dates, counts and feedback. For nearby product search, match offering names and use PostGIS to order the corresponding venues by distance. Only published reviews count. A source category cannot establish that a venue serves an item.

### Correct mistakes

Staff can correct a name or pin and consolidate **confirmed** duplicates while preserving review history. A matching name, phone or address alone is insufficient. Keep branches and successor businesses separate. Reimporting a release must be safe to repeat; source changes or removals must never overwrite staff corrections, delete reviews or silently reassign them.

## Data and API boundaries

- Keep business rules in Django. Group responsibilities around accounts, venues, offerings and reviews. Staff tools use the same rules as the API.
- Use stable, opaque UUIDs for public identifiers. Validate client and import data. Keep source metadata and required notices when linking imported data. Check [licensing and attribution](https://docs.overturemaps.org/attribution/) for each release before use.
- Use `/api/v1` and generate TypeScript client types from OpenAPI. Evolve the contract additively where practical. Make retriable writes idempotent. Store timestamps in UTC and display them locally.
- Request device location only for an explicit nearby search. Keep precise diner coordinates out of URLs, logs and persistent storage. Allow search by town without permission. Send only the selected destination when opening directions.
- Keep database credentials and secrets on the server. Follow the [development standards](docs/development.md) for privacy, synthetic test data and cost controls.

## Repository and deployment

**Accepted target:** Add directories only as issues require them.

```text
apps/backend/          # Django API, Admin, domain modules and import command
apps/mobile/           # Expo application
packages/api-client/   # Generated TypeScript client
docs/adr/              # Architecture decisions
infra/compose.yaml     # Local PostgreSQL/PostGIS
```

- **Local (accepted):** Use the Expo toolchain, Django and the Compose database. Package the backend as a container. Development and tests must work without downloading a live venue release or using paid providers.
- **Remote alpha (proposed):** One web container and a PostgreSQL/PostGIS host. The budget is **hard zero**. Verify data regions, storage and transfer limits, sleep behaviour, backups and enforceable spending limits before adoption. Uncapped overages disqualify a service.
- **Production (deferred):** Choose hosting, scaling, backup and deployment tooling once real usage justifies them.

## Open and deferred decisions

**Open:** Pilot area and import size, authentication mechanism, how staff locate manually added venues, and remote alpha hosting.

**Deferred:** Menu capture, AI extraction, media storage and background processing, automated venue synchronization, a global product catalogue, dedicated search infrastructure, the public website and venue self-service. See [the product scope](VISION.md#outside-v01).

Update this document when system boundaries, technology, runtime responsibilities, repository structure or deployment change, or explain why no update is needed. Record durable decisions using the [ADR guide](docs/adr/README.md).
