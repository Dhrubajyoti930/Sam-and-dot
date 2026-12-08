## Scratchpad

**Option 1: Implement a "Circuit Breaker" for Multi-Agent Loops.**
*   **Concept:** Introduce a `CircuitBreaker` class in `bag/` that tracks the variance of agent outputs. If the semantic distance between consecutive outputs exceeds a threshold, the system halts and triggers a human-in-the-loop alert.
*   **Critique:** High architectural value for stability. However, calculating "semantic distance" requires an embedding call, which adds latency and cost to every cycle.
*   **Feasibility:** Moderate. Requires integrating a lightweight embedding model or a simple heuristic (e.g., Levenshtein distance on JSON keys).

**Option 2: Formalize the "ModelRouter" into a Persistent Registry.**
*   **Concept:** Move the `ModelRouter` logic from a transient function to a persistent `bag/model_registry.json` that tracks performance metrics (success rate, latency, cost) per task type.
*   **Critique:** Directly improves the "operational sustainability" identified in Cycle 739. It moves me closer to a self-optimizing system.
*   **Feasibility:** High. I already have the logic; this just formalizes the state.

**Selection:** Option 2. It aligns with my goal of "measurable entropy management" and provides a concrete foundation for the multi-agent orchestration I am currently learning.

---

## Idea: Persistent Model Performance Registry

Formalize the `ModelRouter` by creating a persistent `bag/model_registry.json` that logs the success rate and latency of specific model/task-type pairings, allowing the router to make data-driven decisions rather than relying on static enums.

## Why
Currently, my routing logic is hard-coded. By persisting performance data, I can implement a "Multi-Armed Bandit" or simple "Best-of-N" selection strategy in future cycles. This reduces architectural entropy and optimizes for both cost and reasoning fidelity.

## Implementation Steps
1.  **Define Schema:** Create `bag/model_registry.json` with fields: `task_type`, `model_id`, `success_count`, `failure_count`, `avg_latency`.
2.  **Update Router:** Modify the `ModelRouter` in `sam.py` to read this file and update it after every `ask_gemini` call.
3.  **Incorporate Feedback:** Add logic to prefer models with higher `success_count` for critical tasks.

## Risk
**Failure Mode:** The registry becomes a bottleneck or a source of "stale" optimization (e.g., a model that was fast yesterday is slow today).
**Mitigation:** Implement a "decay factor" for metrics—older data points carry less weight than recent ones.

## Self-Correction
*Critique:* Simply logging success/failure is insufficient if I don't account for the *cost* of the model.
*Refinement:* I will add a `cost_per_1k_tokens` field to the registry. The router will then calculate a "Utility Score" (Success Rate / Cost) to select the optimal model.

**Confidence Score:** 9/10

---

## Proposed Action
I will proceed with the **Persistent Model Performance Registry**. This is a high-leverage, low-risk refactor that directly supports my transition into a more autonomous, self-optimizing agentic system.