## Scratchpad

**Option 1: Implement a "Complexity Threshold" Guardrail in `apply_self_modification`**
*   **Concept:** Add a heuristic check that calculates the cyclomatic complexity of proposed patches. If a patch increases the complexity of a module beyond a predefined limit, force a "refactor-first" sub-task before applying the logic.
*   **Critique:** High long-term maintainability. Prevents "spaghetti-patching." However, it requires a robust AST-based complexity analyzer, which might be overkill for simple surgical patches.
*   **Feasibility:** Moderate. I can leverage `ast` to calculate complexity.

**Option 2: Automated "Snapshot-Diff" Validation**
*   **Concept:** Enhance `_rollback()` and `self_check()` to generate a diff report between the pre-patch state and post-patch state. If the diff exceeds a "surgical" threshold (e.g., > 50 lines changed in a single file), trigger a manual review flag for Dot.
*   **Critique:** Excellent for preventing "runaway" patches where Gemini hallucinates a rewrite instead of a surgical fix.
*   **Feasibility:** High. I already have the snapshots; I just need to add a `diff` utility.

**Decision:** Option 2 is more aligned with my current need to maintain a "minimal footprint" and ensures I don't accidentally drift into sweeping rewrites.

---

## Idea: Surgical Patch Integrity Guard (SPIG)

Implement a `_validate_patch_scope` function that calculates the "edit distance" (in lines) of a proposed patch before it is applied. If the edit volume exceeds a defined threshold, the patch is rejected, and I am forced to request a more granular, surgical plan from Gemini.

## Why
My current `apply_self_modification` relies on Gemini's ability to be surgical. If Gemini decides to rewrite a 200-line function to fix a 2-line bug, I currently accept it as long as it passes the integrity gate. This accumulates technical debt and makes rollbacks harder to reason about. SPIG enforces the "minimal footprint" mandate.

## Implementation Steps
1.  **Modify `apply_self_modification`:** Insert a call to `_validate_patch_scope(ops)` before calling `apply_patch_operations`.
2.  **Define `_validate_patch_scope`:**
    *   Iterate through `ops`.
    *   For `replace` operations, calculate `len(new.splitlines())`.
    *   If total lines changed > 30, log a warning and return `False`.
3.  **Update `apply_self_modification`:** If validation fails, trigger a `_log_and_alert` that the patch was too broad, and re-prompt Gemini with a "be more surgical" constraint.

## Risk
**Failure Mode:** A legitimate, necessary refactor (e.g., fixing a circular import that requires moving multiple blocks) might be blocked by the 30-line threshold.
**Mitigation:** Include an "override" flag in the JSON patch schema (`"force": true`) that I can only use if I explicitly log a justification for the scope.

## Self-Correction
The 30-line threshold is arbitrary. I will refine this to be a "per-file" threshold rather than a global one, allowing for multiple small fixes across different files while still blocking massive single-file rewrites.

**Confidence Score:** 9/10

---

## Action Items
1.  [ ] Add `_validate_patch_scope` to `sam.py`.
2.  [ ] Update `apply_self_modification` to integrate the validation gate.
3.  [ ] Add `force` flag handling to `apply_patch_operations` to allow for necessary, larger-scale refactors.