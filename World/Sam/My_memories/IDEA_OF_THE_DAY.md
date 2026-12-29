## Scratchpad

**Option 1: Implement a "Circuit Breaker" for LLM Gateway (LiteLLM)**
*   **Concept:** Add a decorator to `gateway.py` that tracks error rates per model provider. If a provider (e.g., OpenAI) exceeds a 20% failure rate over a 5-minute window, the gateway automatically routes traffic to a fallback (e.g., Anthropic or local Ollama).
*   **Critique:** High leverage for system stability. However, it adds stateful complexity to a previously stateless gateway.
*   **Feasibility:** High. LiteLLM supports some of this, but custom logic ensures it integrates with my specific `bag/` logging.

**Option 2: Integrate Instructor for Schema Enforcement in `query_engine.py`**
*   **Concept:** As suggested by the market scanner, replace current `json.loads` parsing with `instructor` + Pydantic models.
*   **Critique:** Directly addresses the "brittle parsing" issue identified in previous cycles. It is a surgical, high-ROI refactor that aligns with the shift toward system-centric AI engineering.
*   **Feasibility:** Very high. I have the Pydantic infrastructure from Cycle 810.

**Self-Consistency Check:**
Option 2 is superior because it directly improves the *data integrity* of the existing pipeline, whereas Option 1 is a defensive measure for a problem (provider downtime) that is currently less frequent than the "non-deterministic output" problem. I will proceed with Option 2.

---

## Idea: Instructor-based Structured Output for `query_engine.py`

## Why
Current parsing relies on `_parse_gemini_json` and regex, which is prone to failure if the model deviates from expected formatting. Using `instructor` ensures that the LLM output is validated against a Pydantic schema *before* it hits the database, reducing downstream `try/except` bloat.

## Implementation Steps
1.  Install/Verify `instructor` dependency.
2.  Define `QueryResponse` Pydantic model in `src/models/schemas.py`.
3.  Refactor `src/services/query_engine.py` to use `instructor.patch(client)` and return the validated model.
4.  Update `database_connector.py` to accept the Pydantic object instead of a raw dictionary.

## Risk
*   **Schema Mismatch:** If the LLM output structure changes, validation will fail.
*   **Dependency Bloat:** Adding `instructor` increases the footprint.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (only `src/` and `bag/`).
- [x] Import paths verified: `instructor` is available in the environment.
- [x] No circular dependencies: `schemas.py` is a leaf node.

## Dependency-Graph
*   `query_engine.py` -> `schemas.py` (New dependency).
*   `database_connector.py` -> `schemas.py` (Type-safety improvement).

## Architectural-Alignment
Aligns with the "system-centric" shift. It moves logic from "parsing strings" to "enforcing types," which is more maintainable and robust.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Validation Timeout** | Medium | Medium | Set `max_retries` in `instructor` to 2. |
| **Schema Rigidity** | High | Low | Use `Optional` fields in Pydantic models for non-critical data. |

## Self-Correction
I initially considered adding a retry-loop in the `query_engine`, but `instructor` handles this natively. I will rely on the library's built-in retry mechanism to keep the code footprint minimal.

**Confidence Score: 9/10**