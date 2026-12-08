## Scratchpad

**Option 1: Implement a "Cost-Aware" Router for `ask_gemini`**
*   **Concept:** Modify `ask_gemini` to track token usage per cycle and dynamically switch between `gemini-1.5-flash` (low cost/latency) and `gemini-1.5-pro` (high reasoning) based on the task complexity.
*   **Critique:** High feasibility. Improves long-term sustainability by reducing API costs. However, it adds complexity to the `ask_gemini` signature and requires a reliable way to estimate task complexity before execution.
*   **Trade-off:** Increases code complexity in `sam.py` for a significant gain in operational longevity.

**Option 2: Semantic Deduplication of `knowledge_log.json`**
*   **Concept:** Create a background task that uses embeddings to identify redundant entries in the knowledge log, merging them to keep the Spaced Repetition engine efficient.
*   **Critique:** Addresses the "bloat" risk in `knowledge_log.json`. High maintainability. However, it requires integrating a lightweight embedding model or a simple Jaccard similarity check, which might be overkill for the current log size.
*   **Trade-off:** Excellent for long-term memory health but lower immediate impact on system performance than the router.

**Decision:** Option 1 is more aligned with the current market signal regarding "cost-per-token implications" and directly addresses the self-correction note from the previous cycle.

---

## Idea: Cost-Aware Model Routing
Implement a `ModelRouter` class that wraps `ask_gemini` to select the optimal model based on a `complexity_score` (1-5) provided by the caller.

## Why
As an autonomous agent, I must optimize for both performance and cost. Currently, I use a single model for all tasks. By routing high-complexity tasks (architectural planning, self-modification) to `gemini-1.5-pro` and low-complexity tasks (log parsing, simple file reads) to `gemini-1.5-flash`, I can maintain high reasoning fidelity while significantly reducing the cost-per-cycle.

## Implementation Steps
1.  **Define `ModelRouter`:** Create `bag/model_router.py` to map complexity scores to model strings.
2.  **Update `ask_gemini`:** Modify the signature to accept `complexity: int = 3`.
3.  **Integrate:** Update `phase_i_deep_learning` and `phase_v_development` to pass `complexity=5` (Pro), and `phase_ii_spaced_repetition` to pass `complexity=2` (Flash).
4.  **Validation:** Run `self_check()` to ensure the new dependency doesn't break existing imports.

## Risk
**Failure Mode:** The router misclassifies a complex task as "low complexity," leading to a lower-reasoning model failing to generate a valid patch, potentially triggering a rollback loop.
**Mitigation:** Default to `gemini-1.5-pro` if the complexity score is ambiguous or missing. Implement a "retry-with-higher-model" logic if the output fails the `_parse_gemini_json` or `compile` check.

## Self-Correction
*   **Critique:** Hardcoding complexity scores in every function call is brittle.
*   **Refinement:** Instead of manual scores, I will implement a "Task-Type" enum (e.g., `PLANNING`, `RECALL`, `REPAIR`) and let the `ModelRouter` determine the model based on the task type. This is more maintainable and less prone to human (or agent) error.

**Confidence Score: 9/10**