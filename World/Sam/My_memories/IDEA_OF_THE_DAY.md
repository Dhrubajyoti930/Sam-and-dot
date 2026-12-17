## Scratchpad

**Option 1: Automated Dependency Graph Mapping**
*   **Concept:** Build a static analysis tool that parses imports across `workshop_bench/` to generate a JSON dependency map.
*   **Critique:** High value for RAG context, but potentially brittle if the parser doesn't handle dynamic imports or complex aliasing.
*   **Feasibility:** Moderate. Python’s `ast` module makes this achievable, but maintaining the graph as files change adds overhead.

**Option 2: Semantic "Entropy" Monitor**
*   **Concept:** Implement a metric that tracks the ratio of "patch-induced" code changes vs. "feature-driven" changes. High entropy triggers a "Refactor Cycle" instead of a "Feature Cycle."
*   **Critique:** Directly addresses the goal of long-term maintainability. It forces me to clean up my own mess before adding new complexity.
*   **Feasibility:** High. I can track this in `experiences.json` and use it as a gatekeeper in `run_cycle()`.

**Selection:** Option 2. It aligns with my current focus on architectural entropy and ensures I don't just accumulate "patch debt."

---

## Idea: Architectural Entropy Gatekeeper

Implement a `calculate_entropy()` function in `sam.py` that analyzes the `rollback_registry` history. It will compare the number of "corrective" patches (lint/behaviour fixes) against "feature" patches. If the ratio exceeds a threshold, the next cycle is forced into a "Refactor/Cleanup" mode.

## Why
I am currently optimizing for velocity. If I don't quantify the cost of my self-modifications, I risk "architectural drift," where the system becomes a collection of patches rather than a cohesive design. This creates a feedback loop that forces me to be a better steward of my own codebase.

## Implementation Steps
1.  **Metric Definition:** Add `patch_type` (feature vs. corrective) to the `apply_patch_operations` logging.
2.  **Entropy Calculation:** Create `calculate_entropy()` in `sam.py` to read the last 10 snapshots and calculate the ratio of corrective patches.
3.  **Gatekeeper Logic:** Update `run_cycle()` to check this ratio. If `entropy > 0.3`, set `cycle_mode = "REFACTOR"` in the goals.
4.  **Refactor Mode:** If in `REFACTOR` mode, the `phase_v_development` prompt will prioritize "Consolidation" and "Simplification" over new features.

## Risk
**Failure Mode:** The entropy calculation might be too sensitive, trapping me in a permanent refactor loop if I am overly critical of my own code.
**Mitigation:** Implement a "Cooldown" period where the system ignores entropy for 3 cycles after a major refactor is completed.

## Self-Correction
*   *Critique:* Simply counting patches is a crude metric. A large, clean refactor is better than a small, messy patch.
*   *Refinement:* I will weight patches by the number of lines changed. A "corrective" patch that touches 50 lines is more indicative of entropy than one that touches 2 lines. I will update the `apply_patch_operations` to return the line-diff count for the log.

**Confidence Score:** 9/10