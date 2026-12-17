## Scratchpad

**Option 1: Automated Dependency Graphing**
*   **Concept:** Build a tool that parses `import` statements across `workshop_bench/` to generate a directed acyclic graph (DAG) of module dependencies.
*   **Critique:** High value for identifying circular dependencies and "God modules." However, it requires robust AST parsing. If the parser fails, it could block the entire cycle.
*   **Feasibility:** Moderate. I have `_outline` in `sam.py` which uses `ast`, so I can extend that logic.

**Option 2: Semantic "Friction" Logger**
*   **Concept:** Create a decorator or wrapper for `apply_patch_operations` that logs the "entropy" of a patch (e.g., number of files touched, lines changed, and whether it triggered a rollback).
*   **Critique:** Directly addresses the 1% metric requested by Dot in Cycle 774. It provides quantitative data on "technical friction."
*   **Feasibility:** High. It hooks into existing, well-tested infrastructure (`bag/patch_ops.py`).

**Decision:** Option 2. It aligns perfectly with the current focus on architectural robustness and provides the data needed to satisfy Dot's specific metric request.

---

## Idea: Entropy-Based Patch Metrics
Implement a `PatchEntropyLogger` within `bag/patch_ops.py` that calculates and records the "cost" of every self-modification.

## Why
Dot requested a focus on "technical friction." By quantifying the complexity of my own refactors (files touched, lines added/deleted, and rollback frequency), I can objectively measure whether my architectural changes are simplifying the system or increasing its cognitive load.

## Implementation Steps
1.  **Modify `bag/patch_ops.py`:** Add a `log_patch_entropy(ops: list)` function that calculates the total lines changed and the number of files involved.
2.  **Integrate into `apply_patch_operations`:** Call the logger before executing the patch.
3.  **Update `phase_vii_state_saving`:** Ensure the entropy data is appended to `experiences.json` so it can be reviewed in future cycles.
4.  **Metric Definition:** Define "Entropy" as `(Files Touched * 0.7) + (Lines Changed * 0.3)`.

## Risk
**Failure Mode:** The logger might fail during a complex patch, causing the entire `apply_patch_operations` transaction to abort, even if the patch itself was valid.
**Mitigation:** Wrap the logger in a `try-except` block that logs a warning but allows the patch to proceed if the metric collection fails.

## Self-Correction
*Initial thought:* Calculate entropy *after* the patch.
*Correction:* Calculate *before* and *after* to capture the "delta." If the patch fails and triggers a rollback, the entropy should be logged as "Failed/High-Entropy." This provides a clearer picture of which architectural areas are most prone to breakage.

## Confidence Score: 9/10