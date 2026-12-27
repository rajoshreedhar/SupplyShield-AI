# ADR-0001: Use Valkey Instead of Redis 8 for Cache and Job Broker

- **Status:** Accepted
- **Date:** 2026-12-27

## Context

SupplyShield AI requires a lightweight, in-memory key-value store to serve as:
- API response and external-adapter cache (`VALKEY_URL`),
- Celery message broker (`CELERY_BROKER_URL`), and
- Celery result backend (`CELERY_RESULT_BACKEND`).

Redis 8 is distributed under a tri-license model including RSALv2, SSPLv1, and AGPLv3. Including AGPLv3 or source-available (non-OSI) infrastructure in the default core stack conflicts with SupplyShield AI's Apache-2.0 permissive-core policy (see [docs/LICENSES.md](../LICENSES.md)).

## Decision

Use **Valkey** (`valkey/valkey:8-alpine`, **BSD 3-Clause**) as the default cache, pub/sub, and Celery broker in [`docker-compose.yml`](../../docker-compose.yml) and [`.env.example`](../../.env.example).

Because Valkey preserves full wire-protocol (RESP) compatibility with Redis, Python clients (`redis`, `celery`) continue to connect over standard `redis://` URLs without custom drivers or application code changes.

## Consequences

### Positive
- Preserves a 100% OSI-permissive, Apache-2.0-compatible core stack with zero copyleft or source-available legal ambiguity.
- Drop-in compatibility with Celery and standard Python Redis clients.
- Zero mandatory cost and minimal memory footprint in the default local-first Docker Compose profile.

### Negative / Trade-offs
- Redis-proprietary modules (e.g., Redis Enterprise extensions) are not available; SupplyShield AI avoids them by design and uses dedicated OSI-permissive engines where needed (PostGIS for geospatial, Qdrant for vector search).

## Alternatives Considered

- **Redis 8 (RSALv2 / SSPLv1 / AGPLv3):** Rejected due to source-available and AGPLv3 licensing restrictions incompatible with the permissive core policy.
- **RabbitMQ (MPL-2.0) + separate cache:** Rejected because running two separate services increases RAM usage and operational complexity in the local-first developer profile.
- **In-memory Python dict / SQLite broker:** Rejected because it does not support multi-process pub/sub or reliable Celery worker coordination.
