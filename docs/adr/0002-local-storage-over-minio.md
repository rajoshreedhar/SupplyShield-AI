# ADR-0002: Use Local Filesystem Storage Instead of AGPL MinIO

- **Status:** Accepted
- **Date:** 2026-12-27

## Context

SupplyShield AI needs basic object/file storage for local uploads, inspection artifacts, and demo assets. Many self-hosted stacks default to MinIO for S3-compatible object storage, but MinIO is licensed under **AGPL-3.0**.

Bundling an AGPL-3.0 service into the core stack conflicts with SupplyShield AI's permissive Apache-2.0 license policy ([docs/LICENSES.md](../LICENSES.md)), and adding an object-storage container increases memory and setup overhead for contributors running the default ~2–3 GB local Docker Compose profile ([docs/ARCHITECTURE.md](../ARCHITECTURE.md)).

## Decision

Default to **local filesystem storage** (`STORAGE_BACKEND=local`, `LOCAL_STORAGE_PATH=./data/uploads` in [`.env.example`](../../.env.example)) for the MVP, local development, and CI.

When distributed S3-compatible object storage is required in production, use **SeaweedFS** (**Apache-2.0**) or another permissively licensed S3-compatible backend behind the storage configuration boundary rather than MinIO.

## Consequences

### Positive
- Eliminates AGPL-3.0 dependencies from the core stack.
- Zero additional containers, ports, credentials, or RAM required for local development and CI.
- Keeps the storage backend configurable so production deployments can switch to Apache-2.0 SeaweedFS without rewriting domain logic.

### Negative / Trade-offs
- Local filesystem storage is single-node and not shared across horizontally scaled backend replicas; multi-replica production deployments must configure an external S3-compatible store such as SeaweedFS.

## Alternatives Considered

- **MinIO (AGPL-3.0):** Excluded from core due to AGPL-3.0 copyleft requirements and unnecessary local resource overhead.
- **Cloud object storage (AWS S3 / GCS / R2) as default:** Rejected because it violates the zero-mandatory-cost and offline local-first invariant.
- **Bundling SeaweedFS in the default Compose profile:** Deferred to optional production deployment to keep the default developer footprint lightweight.
