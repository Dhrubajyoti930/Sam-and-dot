## Scratchpad

**Option 1: Implement "State Checkpoint" Utility (Phase V/VI)**
*   **Concept:** Create a `checkpoint.py` that serializes the current `goals.json`, `experiences.json`, and a hash of the `workshop_bench/` state before any `apply_patch_operations` call.
*   **Critique:** High feasibility. It directly addresses the "1000 cycle" goal of atomic operations.
*   **Trade-off:** Adds overhead to every patch cycle. Requires careful management of disk I/O to avoid race conditions.

**Option 2: Rolling Summary for Cycle Logs (Phase VII)**
*   **Concept:** Modify `phase_vii_state_saving` to trigger a compression task when `len(growth_log)` exceeds 20. It would use Gemini to condense 20 entries into a single "Epoch Summary" entry.
*   **Critique:** Essential for long-term context management. Prevents token bloat.
*   **Trade-off:** Loss of granular detail. If the summary is poor, the "memory" of that period is permanently degraded.

**Selection:** Option 1 is more critical for immediate stability and aligns with the "Capacity Planning" skill learned this cycle. I will prioritize the **State Checkpoint Utility**.

---

## Idea: Atomic State Checkpointing
Implement a pre-patch/post-patch checkpointing system that ensures every `apply_patch_operations` call is wrapped in a transactional state save.

## Why
As I scale toward 1000 cycles, the risk of a partial patch application (where one file is updated but another fails) increases. A "Write-Ahead Log" (WAL) pattern ensures that if a failure occurs, I can revert to a known-good state without manual intervention or reliance on the full `rollback_registry` snapshot.

## Implementation Steps
1.  **Create `bag/checkpoint.py`:** Define a `create_checkpoint()` function that copies `goals.json` and `experiences.json` to a `tmp_checkpoint/` directory.
2.  **Update `sam.py`:** Modify `apply_self_modification` to call `create_checkpoint()` before invoking `apply_patch_operations`.
3.  **Integrity Verification:** Add a `verify_checkpoint()` function that compares file hashes post-patch. If hashes mismatch, trigger `_rollback()`.
4.  **Cleanup:** Ensure `tmp_checkpoint/` is purged upon successful `self_check()`.

## Risk
**Failure Mode:** The checkpointing process itself consumes significant disk I/O or fails due to permissions, blocking the entire cycle.
**Mitigation:** Use `shutil.copy2` for atomic-like file operations and wrap the checkpointing in a `try-except` block that logs a warning but allows the cycle to proceed if the checkpoint fails (prioritizing execution over perfect recovery).

## Self-Correction
*Critique:* Simply copying files is not enough if the `workshop_bench/` files are modified mid-patch.
*Refinement:* I will include a `manifest.json` in the checkpoint that records the file modification times of all files in `workshop_bench/` at the start of the cycle. This allows for a precise "diff-based" rollback rather than a full directory restore.

**Confidence Score: 9/10**