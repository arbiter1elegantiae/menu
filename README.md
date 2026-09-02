# Menu

Menu is a native-mobile-first application for creating structured restaurant menus and sharing trustworthy, dish-level feedback.

## Product

Read the [product vision](VISION.md) before making product or architectural decisions.

## Development

This repository is in its engineering-foundation phase. The local PostgreSQL/PostGIS dependency is available; the mobile application, backend, worker, media storage, CI, and deployment configuration are intentionally not present yet.

### Local PostgreSQL/PostGIS

Prerequisite: [Docker Desktop](https://www.docker.com/products/docker-desktop/) or another Docker installation with Compose v2.

Start the local database:

```sh
docker compose -f infra/compose.yaml up -d --wait
```

Wait for `postgres` to report `healthy`:

```sh
docker compose -f infra/compose.yaml ps
```

Verify PostGIS is available (the command exits nonzero if it is not):

```sh
docker compose -f infra/compose.yaml exec -T postgres psql -U menu -d menu_development -c "SELECT PostGIS_Full_Version();"
```

Stop the service while retaining its local data:

```sh
docker compose -f infra/compose.yaml down
```

Reset the local database and remove its data volume:

```sh
docker compose -f infra/compose.yaml down -v
```

The service listens only on `127.0.0.1:54329` and uses development-only credentials defined in `infra/compose.yaml`. The official PostGIS image currently runs as `linux/amd64`; Docker Desktop emulates it on Apple Silicon. Do not use it for production data.

- [Contributing workflow](CONTRIBUTING.md)
- [System architecture](ARCHITECTURE.md)
- [Development standards](docs/development.md)
- [Architecture Decision Records](docs/adr/README.md)
- [Instructions for coding agents](AGENTS.md)

All nontrivial changes are tracked in [GitHub Issues](https://github.com/arbiter1elegantiae/menu/issues).
