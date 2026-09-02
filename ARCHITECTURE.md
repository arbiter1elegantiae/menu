# Architecture

## Purpose

This document is the living technical map for Menu. It describes what exists, what has been accepted for the MVP, and which decisions remain open. Read it with the [product vision](VISION.md), [development standards](docs/development.md), and [Architecture Decision Records](docs/adr/README.md).

Architecture-affecting changes must update this document or explain why no update is required. Durable decisions that are expensive to reverse also require an ADR.

## Status Model

| Status | Meaning |
| --- | --- |
| Current | Implemented and present in the repository |
| Accepted | Agreed for the MVP but not necessarily implemented |
| Proposed | Under evaluation and not authoritative |
| Deferred | Deliberately outside the current implementation phase |

## Current State

**Current:** The repository contains the product vision, contribution workflow, development standards, agent instructions, GitHub templates, ADR process, and a Compose-managed local PostgreSQL/PostGIS development dependency. It does not yet contain an executable mobile application, backend, worker, media storage implementation, CI workflow, or deployment configuration.

## System Context

```mermaid
flowchart LR
    Diner[Anonymous or registered diner]
    Operator[Future restaurant operator]
    Mobile[Native mobile application]
    Backend[Backend API and administration]
    Worker[Extraction worker]
    Database[(PostgreSQL and PostGIS)]
    Storage[(Private object storage)]
    AI[OCR or multimodal provider]
    Web[Future read-only website]

    Diner --> Mobile
    Mobile --> Backend
    Mobile -->|signed private upload| Storage
    Backend --> Database
    Backend -->|authorize and manage| Storage
    Worker --> Database
    Worker --> Storage
    Worker --> AI
    Operator -. deferred .-> Backend
    Web -. deferred .-> Backend
```

## Product Surfaces

| Surface | Status | Responsibility |
| --- | --- | --- |
| Native mobile application | Accepted | Menu capture, correction, publication, dish feedback, and retention |
| Backend API | Accepted | Authoritative business rules, authorization, persistence, and client contract |
| Django administration | Accepted | Initial moderation, correction, duplicate handling, staff-mediated claims, and operations |
| Public read-only website | Deferred | Search discovery and shared restaurant, menu, and dish pages |
| Restaurant self-management | Deferred | Self-service claims, official menu maintenance, and restaurant analytics |

Reading public content will not require registration when the website is introduced. Creation and interaction remain native-mobile-first.

## Technology Baseline

The baseline is accepted by [ADR 0001](docs/adr/0001-adopt-mobile-first-modular-monolith.md). Patch versions belong in executable lock files once the workspace exists, not in this document.

| Area | Accepted technology | Responsibility |
| --- | --- | --- |
| Mobile | Expo, React Native, TypeScript, Expo Router | One native iOS and Android codebase with native camera and navigation capabilities |
| Backend | Django and Django REST Framework | Modular-monolith API, authorization, migrations, and administration |
| Data | PostgreSQL and PostGIS | Transactional records, constraints, text search, and geospatial queries |
| Media | Private S3-compatible object storage | Original menu photographs and derived media |
| Contract | Versioned REST and OpenAPI | Stable backend boundary and generated TypeScript client types |
| Extraction | Separately runnable Python worker | Asynchronous OCR and structured candidate extraction |
| Packaging | Containers | Consistent local and remote backend processes without requiring Kubernetes |

## Runtime Architecture

**Accepted:** The API and extraction worker are separate runtime processes built from one backend codebase. They share domain modules and PostgreSQL persistence. Infrastructure may initially co-locate the processes, but code must not require that topology.

```mermaid
flowchart TB
    subgraph Client
        Mobile[Expo mobile application]
        Web[Read-only web client - deferred]
    end

    subgraph BackendCodebase[Django modular monolith]
        API[Versioned REST API and admin]
        Worker[Extraction worker process]
        Domains[Domain modules]
        API --> Domains
        Worker --> Domains
    end

    Mobile -->|HTTPS and JSON| API
    Mobile -->|signed private upload| Media
    Web -. future public reads .-> API
    API -->|transactions| DB[(PostgreSQL and PostGIS)]
    Worker -->|job state and candidates| DB
    API -->|authorize and manage| Media[(S3-compatible storage)]
    Worker -->|private reads| Media
    Worker -->|provider adapter| Provider[OCR or multimodal provider]
```

The durable queue implementation remains open. Extraction jobs require at-least-once processing, leases or equivalent ownership, idempotent handlers, bounded retries, and observable terminal failure states.

## Menu Capture Flow

**Accepted target flow:**

1. The mobile application starts or resumes an anonymous contribution session.
2. The diner identifies an existing restaurant or creates a candidate restaurant.
3. The application captures, orders, and compresses one or more menu pages.
4. The backend authorizes short-lived uploads to private object storage.
5. The application uploads directly and the backend records a capture and extraction job.
6. The worker reads the private images and invokes an extraction provider.
7. Provider output is stored as candidate structured data with provenance and confidence.
8. The diner corrects uncertain sections, dishes, descriptions, and prices.
9. Registration is required when the diner publishes the contribution.
10. Publication creates an immutable menu version that another device can browse.

AI output is never authoritative by default. Published facts result from explicit human confirmation or a later restaurant-verification process.

## Domain Boundaries

The backend remains one deployable codebase with modules organized around business responsibilities, not technical layers.

| Module | Responsibility |
| --- | --- |
| Accounts | Anonymous sessions, registration, identity, and contributor authorization |
| Restaurants | Restaurant identity, location, external references, and claims |
| Menus | Captures, menu definitions, immutable versions, sections, and publication |
| Dishes | Restaurant-specific dish identity and versioned menu offerings |
| Contributions | Attribution, corrections, freshness confirmations, and provenance |
| Reviews | Dish feedback, visit context, and aggregate signals |
| Media | Upload authorization, private originals, derivatives, and retention |
| Extraction | Job lifecycle, provider adapters, candidate output, and evaluation metadata |
| Moderation | Reports, administrative actions, duplicate resolution, and audit history |

This table defines ownership boundaries only. Complete schemas, endpoint lists, and internal service classes belong to the feature issues that need them.

## Data And Trust Boundaries

**Accepted principles:**

- Public entities use stable UUIDs that do not expose database sequences.
- Published menu versions are immutable historical snapshots.
- Dish identity is restaurant-specific; global dish normalization is deferred.
- Menu facts retain source, capture time, confirmation state, and applicable provider metadata.
- Original photographs are private. Public derivatives are explicit, sanitized outputs.
- Timestamps are stored in UTC and rendered in the relevant locale.
- Money uses decimal amounts with an ISO 4217 currency code, never binary floating point.
- Allergen and dietary claims retain their source. AI inference is never presented as a safety guarantee.
- Reviews retain dish and visit-time context so changing recipes can be interpreted over time.
- Client input and external-provider output are untrusted until validated by the backend.

## API Principles

**Accepted principles:**

- The application API is versioned under `/api/v1`.
- OpenAPI is the authoritative machine-readable client contract.
- TypeScript client types are generated rather than maintained manually in parallel.
- API evolution is additive where practical because installed clients update asynchronously.
- Commands that can be retried, including upload completion and publication, are idempotent.
- Large media travels directly between the mobile client and object storage through short-lived signed requests.
- Mobile clients never receive database credentials, privileged storage credentials, or AI provider secrets.
- Public read endpoints are introduced only with the public website milestone.

## Target Repository Structure

**Accepted target:** Directories appear only when a linked issue requires them. This tree does not describe the current filesystem.

```text
apps/
  backend/              # Django API, admin, domain modules, and worker entry point
  mobile/               # Expo/React Native application
packages/
  api-client/           # Generated TypeScript contract and client helpers
docs/
  adr/                  # Durable decision records
infra/
  compose.yaml          # Local service dependencies
```

Provider-specific deployment files are added only after a provider is adopted. The repository remains a monorepo without an additional monorepo orchestration framework until build complexity demonstrates a need.

## Deployment Modes

### Local Development

**Accepted:** The mobile application runs through the Expo development toolchain. Backend API, worker, PostgreSQL/PostGIS, and S3-compatible development storage run locally, with service dependencies containerized. Local development must not require a paid external service. External providers use deterministic fakes by default.

### Hard-Zero Remote Alpha

**Proposed:** A container host such as Render Free and a free PostgreSQL/PostGIS plus S3-compatible platform such as Supabase are candidates. Expo Application Services and billing-disabled AI provider free tiers are candidates for builds and controlled extraction benchmarks.

The deployment issue must revalidate current quotas, data regions, sleep behavior, backup limitations, provider terms, and hard spending controls before adoption. A free tier with uncapped overage billing does not satisfy the constraint. Provider selection must not leak into domain code.

### Future Production

**Deferred:** Production cloud provider, high-availability database, durable queue, backup policy, CDN, observability platform, secrets platform, and Terraform topology will be selected after the alpha demonstrates real usage. Production does not imply Kubernetes; managed containers remain the default unless evidence requires additional orchestration.

## Cross-Cutting Constraints

- The initial cloud and runtime budget is hard zero, not a target average.
- Tests use deterministic fakes and never invoke live AI or paid services.
- Live extraction benchmarks are explicit manual operations with quotas, a kill switch, and no automatic quota-error retries.
- Images and precise location are sensitive data and must not appear in logs, fixtures, or issue descriptions.
- Logs are structured and correlate requests and jobs without storing menu image content or secrets.
- Uploads have bounded page counts, file sizes, content types, and retention periods.
- Extraction is asynchronous, retry-safe, idempotent, and observable.
- Domain modules communicate in-process; network service boundaries require demonstrated scaling or ownership needs.
- Elasticsearch, vector databases, microservices, and Kubernetes require evidence that PostgreSQL and managed containers are insufficient.

## Deferred Architecture

- Public read-only web application and search-engine rendering
- Native ordering, payments, and POS integrations
- Restaurant subscriptions and billing
- Global dish normalization
- Personalized recommendation models and vector search
- Elasticsearch
- Real-time collaborative editing
- Production Kubernetes
- Restaurant self-service and analytics

## Open Decisions

- Hard-zero remote alpha hosting and worker topology
- Runtime extraction providers after a reproducible benchmark
- Anonymous-session and registered-authentication implementation
- Restaurant lookup and external place-data provider
- Durable job queue implementation
- Public website technology
- Production cloud provider and infrastructure topology

Each open decision is resolved by a scoped issue and, when durable, an ADR.
