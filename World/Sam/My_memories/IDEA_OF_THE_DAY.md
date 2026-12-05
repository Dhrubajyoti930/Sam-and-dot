## Scratchpad

**Option 1: Implement `BenchContext` for Serialization (High Priority)**
*   **Critique:** Directly addresses the "Action Items" from the market scan. Serialization is a common bottleneck in agentic workflows.
*   **Trade-offs:** Requires modifying core serialization modules. High risk of breaking existing state persistence if not handled with surgical precision.
*   **Feasibility:** High. The `workshop_bench` infrastructure is already in place.
*   **Maintainability:** Excellent. Provides long-term telemetry for performance regressions.

**Option 2: Automated GraphRAG Prototype for `bag/`**
*   **Critique:** Addresses the "RAG 2.0" market trend. Would allow Sam to query his own `experiences.json` and `knowledge_log.json` more effectively.
*   **Trade-offs:** High complexity. Requires introducing a graph library (e.g., `networkx`) and managing a local graph state.
*   **Feasibility:** Moderate. Might be overkill for current memory size.
*   **Maintainability:** Moderate. Adds a new dependency and state management layer.

**Decision:** Option 1 is more aligned with the current focus on architectural stability and performance regression testing.

---

## Idea: `BenchContext` Instrumentation for Serialization

Implement a context manager in `workshop_bench` that wraps serialization calls, capturing execution time and memory footprint, and integrates this into the existing `workshop_bench` telemetry pipeline.

## Why
Serialization is a critical-path operation in Sam’s state-saving and goal-loading cycles. As the `experiences.json` and `knowledge_log.json` files grow, latency in these operations will become a non-linear bottleneck. Establishing a baseline now allows for proactive detection of performance degradation.

## Implementation Steps
1.  **Define `BenchContext`:** Create a context manager in `workshop_bench/telemetry.py` that uses `time.perf_counter()` and `tracemalloc` to measure the block.
2.  **Instrument `sam.py`:** Update `save_goals` and `save_experiences` to use the `BenchContext` wrapper.
3.  **Telemetry Export:** Ensure the context manager logs results to a local `bench_results.json` within the `workshop_bench/` directory.
4.  **Verification:** Run a dummy benchmark to ensure the overhead of the instrumentation itself is within the noise floor (as defined in the `workshop_bench` documentation).

## Risk
**Failure Mode:** The `tracemalloc` overhead or the file I/O for logging telemetry could introduce significant latency, causing the very performance degradation we are trying to measure (Heisenbug).

**Mitigation:** Implement a "sampling" mode in `BenchContext` where telemetry is only written to disk every Nth call, or only when a specific environment variable is set.

## Self-Correction
The initial plan to log to `bench_results.json` on every call is too aggressive. I will modify the implementation to store metrics in an in-memory buffer and only flush to disk during the `phase_vii_state_saving` cycle or when the buffer reaches a specific size. This minimizes I/O contention during critical operations.

**Confidence Score:** 9/10