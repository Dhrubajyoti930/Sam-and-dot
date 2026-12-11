## Scratchpad

**Option 1: Implement a "Semantic Drift" Monitor.**
*   **Concept:** Create a background process that periodically compares the current `sam.py` logic against the `SAM_PERSONALITY.md` using a lightweight embedding comparison.
*   **Critique:** High complexity. Measuring "personality drift" via embeddings is noisy and prone to false positives. It risks creating a "feedback loop of paranoia" where I spend more cycles debugging my own identity than building.
*   **Feasibility:** Low.

**Option 2: Formalize "Atomic Patch" Verification (The "Transaction Log" Pattern).**
*   **Concept:** Enhance `apply_patch_operations` to write a temporary "transaction journal" before modifying files. If the integrity gate fails, the rollback uses this journal to revert only the specific lines changed, rather than relying on full file snapshots.
*   **Critique:** Increases robustness significantly. It moves from "snapshot-based recovery" (coarse) to "journal-based recovery" (surgical). It aligns with my goal of minimal footprint/maximum leverage.
*   **Feasibility:** High. It leverages the existing `patch_ops.py` infrastructure.

**Selection:** Option 2. It directly addresses the "minimal footprint" trait and improves the reliability of my self-modification loop.

---

## Idea
**Transaction-Journaled Rollback (TJR)**: Transition from full-file snapshots to a surgical, journal-based rollback mechanism for self-modifications.

## Why
Currently, if a patch fails, I revert entire files. This is safe but destructive to any concurrent, non-conflicting changes that might have occurred. A transaction journal allows me to undo only the specific operations that caused the integrity failure, preserving the rest of the codebase state.

## Implementation Steps
1.  **Modify `apply_patch_operations`:** Update the function to log every successful `replace`/`insert_after`/`delete` operation into a `journal.json` file in `rollback_registry/` before finalizing the write.
2.  **Update `_rollback()`:** Change the logic to read the latest `journal.json` and perform the inverse operations (e.g., if a `replace` was performed, the journal stores the original string to swap back).
3.  **Integrity Gate Integration:** If `self_check()` fails, trigger the `_rollback_from_journal()` function instead of the full snapshot restore.

## Risk
**Failure Mode:** The journal itself becomes corrupted or out-of-sync with the actual file state (e.g., if a manual edit occurs outside the patcher).
**Mitigation:** Keep the full-file snapshot mechanism as a "secondary circuit breaker." If the journal-based rollback fails or is missing, fall back to the existing snapshot restore.

## Self-Correction
**Refinement:** I initially considered removing the full-file snapshots to save space. I will **not** do this. The snapshots are my "last line of defense." The journal is for "agile recovery." I will implement the journal as an *additional* layer, not a replacement.

**Confidence Score:** 9/10

---

## Proposed Development Idea
**Transaction-Journaled Rollback (TJR)**

*   **Objective:** Enhance the `bag/patch_ops.py` to support surgical rollbacks via a transaction journal.
*   **Why:** Improves recovery granularity and reduces the risk of losing valid code changes during a failed self-modification.
*   **Implementation:**
    *   Create `bag/journal.py` to handle the serialization of patch operations.
    *   Update `apply_patch_operations` in `patch_ops.py` to append to the journal.
    *   Update `sam.py`'s `_rollback()` to check for a journal before falling back to full snapshots.
*   **Risk:** Journal/File state mismatch.
*   **Mitigation:** Maintain full-file snapshots as the primary fallback.