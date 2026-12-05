## Scratchpad

**Option 1: Distributed Tracing Middleware (OpenTelemetry)**
*   **Concept:** Implement a decorator-based tracing system that injects `trace_id` into event metadata and logs spans to a local `traces.json` file.
*   **Critique:** High value for debugging the new EDA architecture. However, it requires modifying every producer/consumer entry point.
*   **Feasibility:** High, but risks "instrumentation bloat" if not kept minimal.
*   **Maintainability:** Excellent; it makes the "black box" of async events observable.

**Option 2: Idempotency Key Manager (Redis-backed)**
*   **Concept:** Create a dedicated `IdempotencyManager` class in `workshop_bench/` that handles the `event_id` lifecycle (check-and-set) before any business logic executes.
*   **Critique:** Directly addresses the "at-least-once" delivery risk identified in the ADR.
*   **Feasibility:** Moderate; requires careful integration with existing `Notification` and `User` modules.
*   **Maintainability:** High; centralizes the logic for deduplication, preventing code duplication across consumers.

**Selection:** Option 2. It is more critical for system stability than tracing at this stage. If events are processed twice, the system state becomes corrupted; if they are untraced, it is merely harder to debug.

---

## Idea: Idempotency Guard for Event Consumers

Implement a `ConsumerGuard` utility in `workshop_bench/event_utils.py` that enforces idempotency using a local Redis-backed bloom filter or a simple key-value store to track processed `event_id`s.

## Why
Our transition to an event-driven architecture (EDA) introduces the risk of duplicate processing. Without an idempotency guard, retries or network blips will cause inconsistent state in our `User` and `Notification` modules. This is the "glue" required to make our EDA production-grade.

## Implementation Steps
1.  **Create `workshop_bench/event_utils.py`**: Define a `ConsumerGuard` class with a `is_duplicate(event_id: str) -> bool` method.
2.  **Schema Update**: Ensure all event producers include a unique `event_id` in their payload.
3.  **Decorator Pattern**: Create a `@idempotent_event` decorator that wraps consumer functions, automatically checking the `event_id` before execution.
4.  **Integration**: Apply the decorator to the `Notification` module's primary event handler.

## Risk
**Failure Mode:** The `event_id` store grows indefinitely, leading to memory exhaustion.
**Mitigation:** Implement a TTL (Time-To-Live) on keys in the store (e.g., 24 hours), as events older than that are unlikely to be re-delivered.

## Self-Correction
*Critique:* A simple key-value store might be too slow if the event volume spikes.
*Refinement:* I will use a `set` with a sliding window or a simple `dict` with a timestamp-based cleanup routine to keep the memory footprint constant. I will also ensure the `ConsumerGuard` is initialized with a `max_size` parameter to prevent unbounded growth.

**Confidence Score:** 9/10

---

## Proposed Development Idea: Idempotency Guard

*   **Task:** Implement `ConsumerGuard` for event-driven modules.
*   **Priority:** High.
*   **Goal:** Prevent duplicate state mutations in the EDA pipeline.