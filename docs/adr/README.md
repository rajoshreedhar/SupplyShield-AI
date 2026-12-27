# Architecture Decision Records (ADRs)

This directory preserves the engineering, licensing, and safety rationale behind SupplyShield AI's key architectural decisions directly in Git.

All decisions here uphold the project's core invariants:
- **Apache-2.0 permissive core:** No viral copyleft (AGPL-3.0) or non-OSI fair-code dependencies in core (see [docs/LICENSES.md](../LICENSES.md)).
- **Zero-mandatory-cost & local-first:** Contributors and CI must be able to run and test the platform locally with no paid APIs or cloud services.
- **Safety & human accountability:** AI outputs inform human operators; irreversible real-world actions require explicit human approval.

## Index

| ID | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| [0000](0000-template.md) | ADR Template | Template | 2026-12-27 |
| [0001](0001-valkey-over-redis-8.md) | Use Valkey Instead of Redis 8 for Cache and Job Broker | Accepted | 2026-12-27 |
| [0002](0002-local-storage-over-minio.md) | Use Local Filesystem Storage Instead of AGPL MinIO | Accepted | 2026-12-27 |
| [0003](0003-sqlite-postgis-portability.md) | Maintain SQLite and PostgreSQL + PostGIS Dual Portability | Accepted | 2026-12-27 |
| [0004](0004-mandatory-hitl-langgraph-interrupt.md) | Enforce Mandatory Human-in-the-Loop Approval via LangGraph Interrupts | Accepted | 2026-12-27 |

## Adding or Updating an ADR

1. Copy [`0000-template.md`](0000-template.md) to `NNNN-short-kebab-title.md` using the next sequential number.
2. Keep each ADR concise (one focused decision per record) and link relevant code or policy files.
3. Add the new record to the index table above.
4. ADRs are **append-only**: if a decision changes later, author a new ADR and mark the previous one `Superseded by ADR-NNNN` rather than rewriting history.
