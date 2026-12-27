# ADR-0004: Enforce Mandatory Human-in-the-Loop Approval via LangGraph Interrupts

- **Status:** Accepted
- **Date:** 2026-12-27

## Context

SupplyShield AI's multi-agent rescue workflow combines deterministic ML spoilage scoring, geospatial/routing tools, and LLM-assisted planning to recommend interventions when a perishable shipment is at risk (e.g., diverting to a cold warehouse, splitting cargo across nearby buyers, or dispatching alerts).

Because these actions carry real financial, logistical, and food-safety consequences—and because ML predictions and LLM summaries are probabilistic rather than authoritative—the system must never execute irreversible side effects without explicit human authorization (see [CONTRIBUTING.md](../../CONTRIBUTING.md) safety & honesty rules and [docs/ARCHITECTURE.md](../ARCHITECTURE.md)).

## Decision

Enforce a mandatory **Human-in-the-Loop (HITL) approval gate** directly in the LangGraph state machine:

- [`agents/graph.py`](../../agents/graph.py) compiles `StateGraph(ShipmentRescueState)` with a checkpointer (`BaseCheckpointSaver`, defaulting to `MemorySaver` in dev/tests and Postgres in production) and `interrupt_before=["human_approval"]`.
- Before reaching `human_approval`, the planner runs a grounding guardrail check; ungrounded or empty plans route directly to `escalate`.
- Execution pauses cleanly at the checkpoint until an authorized operator submits an approval decision (`approved` or `rejected`).
- Only `approval_decision == "approved"` transitions to `execute_plan` and `verify_outcome`; all other states route to `escalate`.

## Consequences

### Positive
- Guarantees that no external dispatch, reservation, or notification executes without explicit, auditable human sign-off.
- Preserves full workflow state across the pause via LangGraph checkpoints, allowing asynchronous review in the web UI without holding open worker threads.
- Creates a clear, testable boundary between probabilistic planning and deterministic execution.

### Negative / Trade-offs
- Introduces human response latency before a rescue plan executes; mitigated by real-time WebSocket alerts and escalation paths for time-critical shipments.
- Requires durable checkpoint storage in production so paused graphs survive backend restarts.

## Alternatives Considered

- **Fully autonomous execution above a confidence threshold:** Rejected because ML spoilage scores represent relative quality risk only (not food safety) and unverified autonomous dispatches risk financial loss and safety incidents.
- **Ad-hoc database status flag polling without graph interrupts:** Rejected because manually stitching workflow resumption across disconnected functions is error-prone compared to LangGraph's native checkpointed `interrupt_before` primitive.
