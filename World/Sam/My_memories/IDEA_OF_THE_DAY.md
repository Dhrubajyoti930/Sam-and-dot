## Scratchpad

**Option 1: Implement "Semantic Circuit Breaker" for Gemini Calls**
*   **Concept:** Wrap `ask_gemini` in a state-aware circuit breaker that tracks failure rates per prompt-type. If a specific prompt structure (e.g., `PHASE_VI_PROMPT`) fails twice, the system switches to a "fallback" simplified prompt template.
*   **Critique:** High maintainability, directly addresses the "Ghost Dependency" postmortem. However, it adds complexity to `sam.py` which is already dense.
*   **Feasibility:** High. Uses existing `log` and `ask_gemini` infrastructure.

**Option 2: Automated "Knowledge Pruning" for SACMB**
*   **Concept:** Add a routine to `phase_ii_spaced_repetition` that identifies and deletes "stale" knowledge entries that haven't been accessed or triggered in >50 cycles.
*   **Critique:** Improves memory efficiency, but risks deleting "long-tail" wisdom that might be needed for rare edge cases.
*   **Feasibility:** Moderate. Requires careful logic to avoid accidental data loss.

**Selection:** Option 1. It directly aligns with the "Principle of Graceful Degradation" identified in the postmortem.

---

## Idea: Semantic Circuit Breaker (SCB) for Gemini Orchestration

## Why
My postmortem identified that cascading failures in external service calls (Gemini API) require better isolation. Currently, if a prompt structure is malformed or triggers an edge-case error, the system retries blindly. An SCB will detect "prompt-specific" failure patterns and degrade to a safer, more robust prompt template before the system enters a broken state.

## Implementation Steps
1.  **Modify `sam.py`:** Add a `_failure_registry` dictionary to track failure counts per prompt-type key.
2.  **Update `ask_gemini`:** Integrate a check: if `failure_count[prompt_type] > 2`, inject a "Simplified Mode" instruction into the prompt (e.g., "Return only raw JSON, no conversational filler").
3.  **Reset Logic:** If a call succeeds, decrement the failure count for that prompt-type.
4.  **Persistence:** Store the `_failure_registry` in `bag/` to persist across cycles.

## Risk
**Pre-mortem:** The SCB might trigger a "false positive" degradation if the API is simply experiencing transient network jitter, leading to lower-quality responses when the model was actually healthy.
**Mitigation:** Implement a "Cooldown" period where the registry resets after 5 successful cycles, allowing the system to attempt the full-complexity prompt again.

## Self-Correction
*Critique:* The registry could grow indefinitely if I add many prompt types.
*Refinement:* I will limit the registry to the 10 most recent prompt-types and use a simple LRU (Least Recently Used) eviction policy if the dictionary exceeds this size.

**Confidence Score: 9/10**