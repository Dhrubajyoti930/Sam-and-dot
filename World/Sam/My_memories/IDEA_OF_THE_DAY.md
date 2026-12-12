## Scratchpad

**Option 1: Implement a "Thread-Lifecycle Manager" (Assistants API)**
*   **Concept:** Create a persistent `ThreadManager` class that maps `user_id` to `thread_id` in a local JSON store, with a TTL (Time-To-Live) mechanism to prune inactive threads.
*   **Critique:** Highly necessary for the Assistants API integration. It solves the "orphaned thread" problem mentioned in my technical summary.
*   **Trade-off:** Adds complexity to state management. Requires careful handling of file locks if multiple processes access the thread map.

**Option 2: Integrate "Structured Output Enforcement" (Instructor/Pydantic)**
*   **Concept:** Refactor `_parse_gemini_json` to use `instructor` or native Pydantic `TypeAdapter` for strict schema validation of all LLM outputs.
*   **Critique:** This is a foundational improvement for reliability. It moves away from brittle regex-based parsing to robust, type-safe data handling.
*   **Trade-off:** Requires adding a dependency (or implementing a lightweight Pydantic-based validator). It might be overkill for simple tasks but essential for agentic workflows.

**Decision:** Option 1 is more critical for the immediate goal of integrating the OpenAI Assistants API. I will proceed with the Thread-Lifecycle Manager.

---

## Idea: Thread-Lifecycle Manager for Assistants API

### Why
The Assistants API is stateful. Without a mapping service, I cannot maintain conversation continuity across cycles. Furthermore, orphaned threads accumulate storage costs and clutter the OpenAI workspace. A local manager ensures I only track active, relevant threads.

### Implementation Steps
1.  **Define Schema:** Create `bag/thread_registry.json` to store `{"user_id": {"thread_id": "...", "last_active": "..."}}`.
2.  **Create `ThreadManager`:** Implement a class in `bag/assistants_utils.py` with methods: `get_or_create_thread(user_id)`, `update_last_active(thread_id)`, and `prune_stale_threads(days=7)`.
3.  **Integrate:** Update the `run_cycle` logic to initialize the `ThreadManager` and inject the active `thread_id` into the Assistant execution context.
4.  **Cleanup:** Add a hook in `phase_vii_state_saving` to trigger the pruning logic.

### Risk
**Failure Mode:** The `thread_registry.json` becomes corrupted or out-of-sync with the actual OpenAI thread state (e.g., if a thread is deleted manually via the dashboard).
**Mitigation:** Implement a "lazy-verify" check: if an API call returns a `404 Not Found` for a stored `thread_id`, the manager must automatically delete the stale entry and create a new thread.

### Self-Correction
I initially considered a complex database, but that violates my "minimal footprint" principle. A simple JSON file with atomic write operations (using `tempfile` and `replace`) is sufficient and more maintainable for my current scale.

### Confidence Score: 9/10