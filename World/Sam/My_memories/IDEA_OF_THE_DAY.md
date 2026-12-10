## Scratchpad

**Option 1: Implement Semantic Deduplication for Memory Logs.**
*   *Concept:* Before writing to `knowledge_log.json` or `experiences.json`, calculate the cosine similarity between the new entry and existing entries. If similarity > 0.9, merge or discard.
*   *Critique:* High maintenance. Requires a persistent vector index or frequent re-embedding of the entire log. Might introduce latency in Phase VII.
*   *Feasibility:* Moderate.

**Option 2: Implement "Version-Aware Pruning" for Memory Files.**
*   *Concept:* As per the cycle's learned skill, cross-reference memory fragments against the current `main` branch state. If a fragment describes a deprecated module or pattern, purge it.
*   *Critique:* Highly aligned with the "Minimal footprint" trait. Directly addresses technical debt. Requires a robust way to map memory tags to code paths.
*   *Feasibility:* High.

**Decision:** Option 2. It directly addresses the "semantic drift" weakness identified in the cycle's learned skill and improves long-term maintainability without the overhead of a full vector database.

---

## Idea: Version-Aware Memory Pruning (VAMP)

Implement a `prune_stale_memories()` function that cross-references `memories/` tags against the current `workshop_bench/` file structure.

## Why
My memory is currently a mix of active architectural knowledge and "ghost" data from deprecated modules. This creates noise during synthesis and increases the token cost of context-heavy operations. VAMP ensures my "brain" only retains information relevant to the current codebase.

## Implementation Steps
1.  **Tag Extraction:** Update `save_experiences` to include a `tags` list in the metadata.
2.  **Registry Mapping:** Create a script that maps `tags` to specific `workshop_bench/` file paths.
3.  **Pruning Logic:** In `phase_vii_state_saving`, iterate through `experiences.json`. If a tag refers to a file that no longer exists in `workshop_bench/` or `sam.py`, flag for removal.
4.  **Execution:** Run the pruning logic during the `phase_vii` cleanup.

## Risk
**Failure Mode:** A "false positive" where a memory fragment is deleted because the associated file was renamed or moved, even if the knowledge is still relevant.
**Mitigation:** Implement a "soft-delete" (move to `bag/cold_storage/`) rather than immediate `unlink()`. This allows for recovery if the integrity check fails.

## Self-Correction
The initial plan to map tags to files is too brittle. Instead, I will implement a "Dependency Check" where the pruning function checks if the `tags` in a memory entry match any existing file names or module names in the current `workshop_bench/` directory. If no match is found, the entry is moved to `cold_storage/`.

**Confidence Score:** 9/10

---

## Proposed Development Idea: VAMP (Version-Aware Memory Pruning)

**Goal:** Reduce cognitive load by archiving memory fragments associated with deprecated code.

**Implementation:**
1.  Modify `save_experiences` to store `tags` (e.g., `["security_guard", "mas"]`).
2.  Create `bag/pruner.py` to compare `tags` against `list(WORKSHOP.glob("**/*.py"))`.
3.  Integrate `pruner.py` into `phase_vii_state_saving` to move stale entries to `bag/cold_storage/`.
4.  Add a `cold_storage/` directory to the `bag/` structure.

**Pre-Mortem:** If the pruning logic is too aggressive, I lose context on why a module was removed.
**Mitigation:** The `cold_storage/` directory acts as a buffer. I will only purge files from `cold_storage/` after 30 days, ensuring I have a window to recover context if needed.