# ADR-0003: Maintain SQLite and PostgreSQL + PostGIS Dual Portability

- **Status:** Accepted
- **Date:** 2026-12-27

## Context

SupplyShield AI relies on **PostgreSQL 16 + PostGIS** in Docker and production deployments for multi-user concurrency, transactional integrity, and geospatial queries (discovering temperature-compatible warehouses and nearby buyers within a radius).

However, requiring a running PostgreSQL + PostGIS server for every local script, quick prototype, or CI test run slows down contributor onboarding and increases CI runtime and complexity.

## Decision

Support **SQLite** as a zero-setup local development and test database alongside **PostgreSQL 16 + PostGIS** for Docker and production:

- [`backend/app/core/config.py`](../../backend/app/core/config.py) defaults `database_url_sync` to a local SQLite file (`sqlite:///./data/local/supplyshield_dev.sqlite`) when no Postgres URL is provided.
- [`backend/app/db/session.py`](../../backend/app/db/session.py) configures SQLite connections with `check_same_thread=False`, creates parent directories automatically, and enforces referential integrity via `PRAGMA foreign_keys=ON`.
- [`backend/alembic/env.py`](../../backend/alembic/env.py) enables `render_as_batch=True` when targeting SQLite so schema migrations run cleanly on both dialects.
- [`docker-compose.yml`](../../docker-compose.yml) provisions `postgis/postgis:16-3.4-alpine` for full local-stack and production geospatial workloads.

## Consequences

### Positive
- Contributors can run `pytest` and start the FastAPI backend immediately without Docker or external database setup.
- GitHub Actions CI ([`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)) executes the full backend test suite quickly with zero external service containers.
- Production deployments still gain full PostgreSQL 16 concurrency and PostGIS spatial indexing.

### Negative / Trade-offs
- SQLAlchemy models and Alembic migrations must remain dialect-portable (avoiding unguarded Postgres-only DDL in shared migrations).
- PostGIS-specific spatial functions cannot be executed natively inside SQLite; geospatial services must use portable coordinate math fallbacks or guard PostGIS queries by dialect.

## Alternatives Considered

- **PostgreSQL + PostGIS only:** Rejected because it raises the onboarding barrier for contributors without Docker and slows down unit-test feedback loops.
- **SQLite only:** Rejected because SQLite lacks native PostGIS spatial indexing and the concurrent write throughput required for production telemetry ingestion and multi-tenant operations.
