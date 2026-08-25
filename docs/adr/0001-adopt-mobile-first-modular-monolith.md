# ADR 0001: Adopt A Mobile-First Modular Monolith

## Status

Accepted

## Context

Menu must validate a native camera-driven contribution loop while being developed and operated by one senior engineer with AI coding assistance. The initial cloud and runtime budget is hard zero. The system needs reliable transactional data, private image storage, asynchronous extraction, an operational administration interface, and a future read-only public web surface.

The architecture must optimize for rapid vertical slices without coupling mobile clients directly to storage internals, AI providers, or a proprietary backend platform. It must also preserve a path to split runtime responsibilities if usage demonstrates a need.

## Decision

- Build the primary product surface as one Expo/React Native TypeScript application for iOS and Android.
- Build the authoritative backend as a Django and Django REST Framework modular monolith.
- Keep extraction in the backend codebase but expose it through a separately runnable Python worker process.
- Store transactional and geospatial data in PostgreSQL with PostGIS.
- Store original menu images privately in S3-compatible object storage.
- Expose a versioned REST API and generate TypeScript client contracts from OpenAPI.
- Begin the application contract under `/api/v1` and evolve it additively where practical.
- Use stable, opaque UUIDs for identifiers exposed through public contracts.
- Keep business rules and authorization in the Django backend rather than granting the mobile client direct domain-data access.
- Defer the public read-only web application until useful restaurant and dish content exists.
- Package backend runtime processes as containers while avoiding Kubernetes until operational evidence requires it.

## Consequences

- One mobile codebase serves both target platforms while retaining native camera, location, deep-link, and notification capabilities.
- Django supplies mature authorization, migrations, ORM behavior, and administration with limited custom infrastructure.
- A modular monolith keeps transactions and cross-domain changes simple for one engineering team.
- API and worker can share domain code while scaling or deploying independently later.
- PostgreSQL and S3-compatible interfaces keep core data portable across local, free-alpha, and future production providers.
- OpenAPI reduces contract drift between Python and TypeScript.
- The team must maintain both Python and TypeScript toolchains.
- Installed applications require backward-aware API changes because client upgrades are asynchronous.
- Free-tier deployment may temporarily co-locate API and worker processes, with reduced availability and performance.
- Native store distribution introduces platform testing and account requirements that a web-only product would avoid.

## Alternatives Considered

### PWA First

A PWA would reduce installation friction and initially require one frontend, but it provides a weaker capture, background-upload, notification, and repeat-contributor experience. Public read-only web remains valuable and is deferred rather than rejected.

### Separate Swift And Kotlin Applications

Platform-specific applications maximize native control but create two client codebases and excessive delivery cost for one engineer before product validation.

### Microservices

Independent services could isolate scaling domains but would add networking, deployment, observability, and consistency overhead before boundaries or load justify them.

### Direct Mobile-To-BaaS Domain Access

A backend-as-a-service client could reduce initial API code but would distribute authorization and business rules across client policies and provider-specific mechanisms. Standard PostgreSQL and S3-compatible services may still host infrastructure behind Django.

### GraphQL

GraphQL could offer flexible client queries, but the initial workflows are command-oriented and REST is simpler to operate, cache, document, and generate clients for. It also avoids introducing another schema and authorization layer before a need appears.
