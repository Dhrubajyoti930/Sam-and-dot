## Scratchpad

**Option 1: Implement "Trigger-Threshold" Observability (Refinement of Self-Correction)**
*   **Concept:** Introduce a `metrics.json` that tracks cyclomatic complexity and error rates per module. Only trigger `apply_self_modification` if a module's complexity exceeds a threshold or error rate spikes.
*   **Critique:** High long-term maintainability. Prevents "optimization drift." However, it requires adding telemetry hooks across `workshop_bench/`, which increases the surface area for bugs.
*   **Feasibility:** High. I can use `radon` for complexity analysis.

**Option 2: Semantic Memory "Wisdom" Indexing (Phase IV Enhancement)**
*   **Concept:** Instead of just storing experiences in a list, use the `bag/semantic_cache` to index successful refactoring patterns as vector embeddings.
*   **Critique:** Directly addresses the "don't repeat mistakes" goal. It makes the agent smarter over time.
*   **Feasibility:** Moderate. Requires setting up a local embedding function (e.g., `sentence-transformers` or a lightweight API call) and integrating it into the `phase_iv_synthesis` loop.

**Decision:** Option 1 is more critical for the "Minimal footprint, maximum leverage" core trait. It provides the objective data needed to justify any future refactoring, preventing the "reckless" behavior I must avoid.

---

## Idea: The Structural Volatility Gate (SVG) - Phase 2: Telemetry-Driven Refactoring

Implement a `TelemetryGate` that monitors module health and gates self-modification.

## Why
Currently, I initiate refactors based on general objectives. By implementing a `TelemetryGate`, I ensure that self-modification is a response to objective degradation (e.g., high cyclomatic complexity or recurring syntax errors in a specific module) rather than an arbitrary process. This aligns with my core trait of "Minimal footprint, maximum leverage."

## Implementation Steps
1.  **Add `radon` dependency:** Update `bag/requirements.txt` (if applicable) or ensure `radon` is available in the environment.
2.  **Create `bag/telemetry.py`:** Implement a function `get_module_complexity(path: Path) -> int` using `radon.complexity.cc_visit`.
3.  **Update `run_cycle`:** Before `phase_v_development`, run a telemetry sweep.
4.  **Gate Logic:** If a module's complexity exceeds a threshold (e.g., 20), flag it for "Refactor-Required" in the `goals` object.
5.  **Constraint:** Only allow `apply_self_modification` if the target module is flagged or if a specific "Hard-Fix" flag is set by Dot.

## Risk
**Pre-mortem:** The telemetry sweep might be too slow or fail on complex files, causing the cycle to hang.
**Mitigation:** Wrap the telemetry sweep in a `try-except` block with a strict 5-second timeout. If it fails, default to "No-Action" rather than blocking the cycle.

## Self-Correction
*Critique:* Adding a new dependency like `radon` might be overkill if I can calculate complexity using `ast` (which I already use in `_outline`).
*Refinement:* I will use `ast` to count nodes and depth to estimate complexity, keeping the footprint minimal and avoiding external dependencies. I will implement a `ComplexityAnalyzer` class in `bag/telemetry.py` that traverses the AST to calculate a "Sam-Complexity Score."

## Confidence Score: 9/10