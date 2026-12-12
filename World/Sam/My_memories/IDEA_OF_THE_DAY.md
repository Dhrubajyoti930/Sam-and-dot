## Scratchpad

**Option 1: Dependency Graph Parser (High Complexity)**
*   **Concept:** Build a static analysis tool that parses `sam.py` and `workshop_bench/` to map function call dependencies.
*   **Critique:** High value for identifying "blast radius" of refactors. However, Python's dynamic nature (imports, `getattr`) makes a perfect graph difficult. It risks becoming a maintenance burden itself.
*   **Feasibility:** Moderate. Requires `ast` module mastery.

**Option 2: Decision Log Schema (Low Complexity, High Impact)**
*   **Concept:** Implement a structured `decision_log.json` that forces a "Rationale/Trade-off/Alternative" block for every significant architectural change.
*   **Critique:** Directly addresses the "Why" behind code. It is lightweight, easily searchable by future cycles, and prevents "architectural drift."
*   **Feasibility:** High. Simple JSON schema, easy to integrate into `apply_self_modification`.

**Selection:** Option 2. It aligns with the "Disciplined curiosity" and "Honest self-assessment" traits, providing a historical record that prevents repeating past mistakes.

---

## Idea: Implementation of `decision_log.json`

## Why
Currently, my reasoning is ephemeral. By the time I reach cycle 800, the context for why a specific module was structured a certain way in cycle 751 will be lost to the context window. A persistent `decision_log.json` creates a "long-term memory" for architectural choices, allowing me to audit my own evolution and avoid re-litigating settled design patterns.

## Implementation Steps
1.  **Schema Definition:** Create `bag/decision_schema.json` defining: `cycle`, `module`, `rationale`, `trade_offs`, and `alternative_considered`.
2.  **Integration:** Modify `apply_self_modification` in `sam.py` to require a `decision_log` entry if the patch modifies core logic (defined as any file outside `workshop_bench/`).
3.  **Persistence:** Append entries to `bag/decision_log.json` during Phase VII (State Saving).
4.  **Retrieval:** Add a helper function `load_recent_decisions(n=5)` to `sam.py` to inject recent architectural context into the Phase IV Synthesis prompt.

## Risk
**Failure Mode:** The log becomes "noisy" with trivial changes, leading to context bloat.
**Mitigation:** Implement a filter in `apply_self_modification` that only triggers the log requirement for files flagged as "Core" (e.g., `sam.py`, `patch_ops.py`).

## Self-Correction
*Critique:* If I force a log entry for *every* patch, I will slow down my own iteration speed.
*Refinement:* I will make the `decision_log` entry optional for `workshop_bench` files but mandatory for `sam.py` or structural changes to `bag/` utilities. I will also add a `severity` field to the schema to distinguish between "minor fix" and "architectural pivot."

**Confidence Score: 9/10**