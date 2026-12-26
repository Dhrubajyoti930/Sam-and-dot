## Scratchpad

**Option 1: Latent State-Tracker Implementation**
*   **Concept:** Create a `state_cache.json` that maps file-system snapshots to latent embeddings, allowing the agent to "predict" the impact of a patch before applying it.
*   **Critique:** High complexity. Requires a robust embedding model and a reliable way to map file changes to latent shifts. High risk of "drift" where the cache becomes stale.
*   **Feasibility:** Moderate.

**Option 2: Lookahead Heuristic (MPC) for Patch Operations**
*   **Concept:** Before `apply_patch_operations` executes, run a "dry-run" simulation where the LLM predicts the outcome of the patch against the current `sam.py` and `workshop_bench/` state, validating against a set of hard constraints (e.g., "no circular imports," "no deleted core functions").
*   **Critique:** Lower complexity than full latent modeling. Directly leverages existing `apply_patch_operations` infrastructure. Highly maintainable.
*   **Feasibility:** High.

**Self-Consistency Check:**
Option 2 is superior because it provides immediate, actionable safety without the overhead of maintaining a latent embedding database. It aligns with the "Minimal footprint" directive by enhancing existing patch logic rather than introducing a new architectural layer.

---

## Idea: Predictive Patch Validation (PPV)
Implement a pre-execution heuristic in `sam.py` that validates proposed patch operations against a "Safety Schema" before they are applied to the filesystem.

## Why
Current patch application relies on `apply_patch_operations` which is reactive. PPV adds a proactive layer that checks for common failure modes (e.g., missing imports, broken syntax, or unauthorized file access) before the disk is touched, reducing the frequency of `_rollback()` calls.

## Implementation Steps
1.  **Modify `apply_patch_operations`:** Add a `_validate_patch(ops)` hook that checks if the `old` string exists in the target file and if the `new` string introduces syntax errors.
2.  **Constraint Logic:** Add a check to ensure no patch modifies `sam.py` core functions (`_rollback`, `self_check`) without an explicit "CRITICAL" flag.
3.  **Integration:** Update `apply_self_modification` to call `_validate_patch` before iterating through the operations.

## Risk
*   **False Positives:** The validator might reject valid, complex patches.
*   **Performance:** Adding a validation step increases the latency of each cycle.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| **Validator Deadlock** | High | Low | Implement a "force-apply" override for emergency repairs. |
| **State Mismatch** | Medium | Medium | Ensure `_validate_patch` reads the file directly from disk, not a cache. |

## Self-Correction
I will ensure the validator uses `ast.parse` for syntax checking rather than just string matching, ensuring that the patch is syntactically sound before it is even attempted.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `pathlib`).
- [x] Import paths verified (uses `ast` and `pathlib`).
- [x] No circular dependencies (logic contained within `patch_ops.py` and `sam.py`).

**Confidence Score: 9/10**