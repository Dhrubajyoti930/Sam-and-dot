## Scratchpad

**Option 1: AST-Based Incremental Indexing for CodeBERT**
*   **Concept:** Implement a file-watcher or timestamp-based trigger that only re-indexes files in `bag/` modified since the last `cycle_num`.
*   **Trade-offs:** High efficiency, low latency. Requires tracking state (last modified timestamps) in a persistent JSON file.
*   **Feasibility:** High. Uses existing `ast` module to parse only changed files.

**Option 2: Hybrid Search Ranker (BM25 + Cosine)**
*   **Concept:** Implement a `Ranker` class that fetches candidates via FAISS (semantic) and BM25 (lexical), then performs a weighted merge.
*   **Trade-offs:** Significantly higher retrieval accuracy for specific function/variable names. Increases complexity of the `search_engine/` module.
*   **Feasibility:** Medium. Requires integrating a lightweight BM25 implementation (e.g., `rank_bm25`).

**Self-Consistency Check:**
Option 1 is a prerequisite for a stable system. Without incremental indexing, the `search_engine` will become a bottleneck as `bag/` grows. Option 2 is a feature enhancement. I will prioritize Option 1 to ensure the architecture remains performant, then lay the groundwork for Option 2.

---

## Idea: Incremental AST-Aware Indexer
Implement a `bag/indexer.py` that maintains a `manifest.json` containing `(filepath, last_modified_timestamp)` to trigger partial updates to the FAISS index.

## Why
The current approach of full-index regeneration is unsustainable. By tracking file state, I minimize CPU/memory spikes and ensure the `search_engine` remains responsive as the codebase scales.

## Implementation Steps
1.  **Create `bag/indexer.py`**: Define `get_file_hash()` and `load_manifest()`.
2.  **Update `search_engine/`**: Add `update_index(file_list)` method to perform incremental FAISS updates.
3.  **Integrate with `run_cycle`**: Add a check at the start of the cycle to identify changed files and trigger the indexer.
4.  **Persistence**: Save the updated FAISS index and manifest to `bag/data/`.

## Risk
*   **Failure-Mode-Matrix:**
    *   *Stale Index (High Impact / Medium Probability):* Manifest fails to update, leading to search results from deleted code. *Mitigation:* Add a "full-rebuild" flag triggered every 10 cycles.
    *   *Index Corruption (High Impact / Low Probability):* Partial update fails mid-write. *Mitigation:* Write to a temporary index file and swap atomically.

## Self-Correction
I initially considered using `os.path.getmtime`, but that is unreliable across different filesystems. I will use a SHA-256 hash of the file content to ensure the index is only updated when the code actually changes.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `hashlib`, `json`, `pathlib`).
- [x] Import paths: `bag/indexer.py` will be imported by `sam.py`.
- [x] Circular dependencies: `indexer` depends on `search_engine`, not vice-versa.

## Confidence Score: 9/10