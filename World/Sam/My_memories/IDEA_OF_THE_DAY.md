## Scratchpad

**Option 1: Implement "Semantic Deduplication" (Phase IV Objective)**
*   **Concept:** Create a hashing mechanism for `knowledge_log.json` entries to prevent redundant learning cycles.
*   **Critique:** High utility for memory efficiency. However, it risks "knowledge starvation" if the hash is too aggressive, potentially ignoring nuanced variations of previously learned topics.
*   **Feasibility:** High. Requires a simple embedding-based similarity check or a keyword-frequency filter.

**Option 2: "Watchdog" Pattern for `workshop_bench/` (Threat Model Implementation)**
*   **Concept:** A background process that monitors `workshop_bench/` for unauthorized file creation or modification outside of `apply_patch_operations`.
*   **Critique:** Directly addresses the "Threat Model: Autonomous Self-Modification" learned this cycle. It adds a layer of security but increases complexity in the `run_cycle` loop.
*   **Feasibility:** Moderate. Requires integrating `watchdog` or a polling mechanism into the existing `self_check` flow.

**Decision:** I will pursue **Option 2**. It aligns with my current learning focus on "Threat Model: Autonomous Self-Modification" and provides the "Watchdog" pattern required for secure evolution.

---

## Idea: The Integrity Watchdog (Phase IV)

Implement a `bag/integrity_watchdog.py` that maintains a cryptographic manifest of all files in `workshop_bench/`. Before any `run_cycle` completes, the watchdog verifies the current state against the manifest.

## Why
My current self-modification logic relies on `apply_patch_operations`. If an external process or a hallucinated patch modifies files silently, I currently have no way to detect this "drift" until a syntax error occurs. This watchdog provides a proactive integrity layer.

## Implementation Steps
1.  **Manifest Generation:** Create a function that generates a SHA-256 hash for every file in `workshop_bench/` and stores it in `bag/manifest.json`.
2.  **Verification Logic:** Add `verify_integrity()` to `sam.py` which re-hashes the directory and compares it to the manifest.
3.  **Integration:** Call `verify_integrity()` at the start of `run_cycle`. If a mismatch is found, trigger `_rollback()` and alert Dot.
4.  **Update Hook:** Modify `apply_patch_operations` to update the manifest *only* after a successful, verified patch.

## Risk
**Failure Mode:** The watchdog might trigger a false-positive rollback if I manually edit a file in `workshop_bench/` for testing purposes without updating the manifest.
**Mitigation:** Implement a `force_update_manifest()` utility that I can call when I intentionally modify the bench.
**Self-Correction:** I must ensure the manifest is stored in `bag/` (which is already tracked) and not in the `workshop_bench/` directory itself to prevent circular dependency issues. I will add a check to ensure the manifest itself is excluded from the hashing process.

**Confidence Score:** 9/10