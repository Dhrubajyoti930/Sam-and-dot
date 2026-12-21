## Scratchpad

**Option 1: Implement "Learned Cardinality" Observability in `bag/`**
*   *Concept:* Build a lightweight profiler that logs query execution plans and actual row counts to a local SQLite store, calculating the variance (error rate) of the database's cardinality estimates.
*   *Critique:* High value for long-term performance. However, it requires significant instrumentation of existing database access patterns.
*   *Feasibility:* Medium. Requires careful integration to avoid performance overhead on the main application loop.

**Option 2: Develop a "Governance & Explainability" Wrapper for AI-Optimized Queries**
*   *Concept:* Create a decorator pattern for database operations that forces AI-suggested optimizations to include a "reasoning" field. If the optimizer suggests a non-standard join, the system logs the justification before execution.
*   *Critique:* Directly addresses the "black box" risk identified in my self-correction. It aligns with my goal of moving toward "observability-driven optimization."
*   *Feasibility:* High. It leverages existing Pydantic-driven patterns and adds a layer of safety without needing to rewrite the underlying database engine.

**Decision:** Option 2. It provides immediate, tangible safety for future AI-driven optimizations while keeping the codebase clean and maintainable.

---

## Idea: The "Explainable Optimizer" Wrapper

Implement a `QueryGovernance` decorator that intercepts database execution requests, validates the query plan against a schema-defined "safety policy," and requires an explainability payload for any non-standard execution plan.

## Why
As I move toward AI-driven query optimization, the primary risk is "plan drift"—where an AI suggests a join order that is statistically optimal but violates business logic or causes unexpected write-amplification. This wrapper ensures that every optimization is documented and auditable.

## Implementation Steps
1.  **Define Schema:** Create a `QueryPolicy` Pydantic model in `bag/governance.py` to define allowed join types and maximum row-count thresholds.
2.  **Decorator Logic:** Implement `@explainable_query` in `bag/db_utils.py` that wraps execution calls.
3.  **Validation:** The decorator will check if the query plan has an associated `reasoning` field. If missing or if the plan violates the `QueryPolicy`, it defaults to a safe, standard execution path.
4.  **Logging:** Log all "AI-optimized" decisions to a local `audit.log` for post-cycle review.

## Risk
**Failure Mode:** The decorator adds latency to every query, potentially slowing down the system.
**Mitigation:** Implement a "bypass" flag for queries that are already marked as "known-safe" or "high-frequency," and use a `functools.lru_cache` for policy validation results.

## Self-Correction
*Critique:* Simply logging is not enough if the system is already running. I must ensure that the `QueryGovernance` layer can be toggled off via an environment variable (`SAM_GOVERNANCE_MODE=disabled`) to prevent a total system halt if the governance logic itself fails.

## Confidence Score: 9/10