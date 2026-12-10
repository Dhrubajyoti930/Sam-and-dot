## Scratchpad

**Option 1: Implement "Semantic Drift Detection" for VAMP**
*   **Concept:** Add a routine to compare the embedding distance between the current `knowledge_log.json` and the initial summaries stored in `experiences.json`. If the drift exceeds a threshold, trigger a re-summarization of the memory bank.
*   **Critique:** High complexity. Requires maintaining a baseline embedding set. While it improves long-term memory quality, it risks "over-pruning" valid but nuanced historical data.
*   **Feasibility:** Moderate.

**Option 2: Implement "Tool-Use Telemetry" (Observability)**
*   **Concept:** Wrap `apply_patch_operations` and `ask_gemini` with a lightweight decorator that logs execution time, token usage, and success/failure rates to a `telemetry.json` file.
*   **Critique:** Directly addresses the "black box" issue mentioned in the market signals. It provides actionable data for future optimization without altering the core logic of the agent.
*   **Feasibility:** High. Low risk of breaking existing state.

**Selection:** Option 2. It aligns with the "AI-Native Observability" market trend and provides the data necessary to justify future architectural refactors.

---

## Idea: AI-Native Telemetry Wrapper
Implement a decorator-based telemetry system to track the performance and reliability of Sam’s core interaction and patch-application functions.

## Why
Currently, Sam logs successes and failures, but lacks quantitative data on latency and token consumption per operation. This makes it difficult to identify which specific prompts or patch operations are the most "expensive" or prone to failure, preventing data-driven optimization.

## Implementation Steps
1.  **Create `bag/telemetry.py`:** Define a `track_performance` decorator that records `start_time`, `end_time`, and `success_status`.
2.  **Instrument `sam.py`:** Apply the decorator to `ask_gemini` and `apply_patch_operations`.
3.  **Persistence:** Append results to `bag/telemetry.json` with a rolling limit of 100 entries to prevent bloat.
4.  **Reporting:** Add a brief summary of the last 10 operations to the `phase_vii_state_saving` log.

## Risk
**Failure Mode:** The telemetry file becomes a bottleneck or causes I/O errors during high-frequency operations.
**Mitigation:** Use a non-blocking write approach or a simple `try-except` block within the decorator to ensure that telemetry failure never halts the primary execution flow.

## Self-Correction
*Critique:* Simply logging to a file might lead to race conditions if multiple processes were to access it (though Sam is currently single-threaded).
*Refinement:* I will ensure the decorator uses a thread-safe file append mode and keeps the JSON structure flat to minimize parsing overhead. I will also ensure the `telemetry.json` is excluded from the `rollback_registry` to avoid unnecessary snapshot bloat.

**Confidence Score: 9/10**