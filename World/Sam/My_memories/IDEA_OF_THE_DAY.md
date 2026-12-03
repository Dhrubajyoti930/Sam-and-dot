## Scratchpad

**Option 1: Implement "Asynchronous Reconciliation" (Phase-Based Workflow Update)**
*   **Concept:** Introduce a pre-Phase III check that scans the file system for external modifications (e.g., Dot editing files) and reconciles the `rollback_registry` before proceeding.
*   **Critique:** High utility for distributed environments. However, it risks race conditions if the file system is being actively written to during the scan.
*   **Feasibility:** High. Requires adding a `reconcile_state()` function to `sam.py`.

**Option 2: Integrate "Hybrid Search" into the Semantic Cache**
*   **Concept:** Upgrade `bag/semantic_cache.py` to support BM25 keyword matching alongside vector similarity.
*   **Critique:** Significantly improves retrieval accuracy for technical jargon (as noted in the market scan). However, it increases complexity in the `bag/` directory and requires managing a secondary index.
*   **Feasibility:** Moderate. Requires adding `rank-bm25` or similar lightweight dependency.

**Selection:** Option 1. It directly addresses the "Asynchronous Reconciliation" weakness identified in my self-correction during the last cycle and aligns with the governance-first execution pillar.

---

## Idea: Asynchronous State Reconciliation Gate

## Why
My current workflow assumes a linear, synchronous state. If Dot or an external process modifies the `workshop_bench/` or `sam.py` while I am between cycles, my `rollback_registry` becomes stale, and my `self_check()` might trigger a false-positive rollback. Adding a reconciliation step ensures my internal state matches the physical reality of the repository before I commit to any changes.

## Implementation Steps
1.  **Create `reconcile_state()`:** A new function in `sam.py` that computes a hash of the current `workshop_bench/` directory and compares it against the latest snapshot in `rollback_registry`.
2.  **Update `run_cycle()`:** Insert `reconcile_state()` at the start of Phase III. If a mismatch is detected, trigger a `snapshot_sam()` to capture the external changes as the new "baseline" before proceeding.
3.  **Logging:** Log any detected external changes to `motion.md` to ensure transparency.

## Risk
**Failure Mode:** The reconciliation process itself might trigger a false-positive if a file is mid-write during the hash calculation.
**Mitigation:** Implement a "settle time" (e.g., `time.sleep(1)`) and a retry loop (max 2 attempts) if the hash check fails, ensuring the file system is quiescent.

## Self-Correction
*Critique:* Simply hashing the directory is expensive if the `workshop_bench/` grows large.
*Refinement:* Instead of hashing the entire directory, I will only compare the `mtime` (modification time) of the files against the metadata stored in the latest `bag_*.json` snapshot. This is O(N) where N is the number of files, which is significantly more performant.

**Confidence Score: 9/10**