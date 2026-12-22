## Scratchpad

**Option 1: Speculative RAG Re-ranking**
*   **Concept:** Implement a lightweight "draft" re-ranker (e.g., a tiny cross-encoder or a simple BM25-based heuristic) to filter retrieved documents before passing them to the target LLM.
*   **Critique:** High impact on RAG precision. However, it adds a dependency on a secondary model or complex indexing logic, potentially increasing the maintenance surface of `bag/`.
*   **Feasibility:** High, given the existing `Qdrant` integration patterns.

**Option 2: KV Cache Eviction Policy (LRU/LFU)**
*   **Concept:** Implement a custom KV cache manager in `workshop_bench/` that tracks token usage and evicts the least-used context blocks when memory thresholds are hit.
*   **Critique:** Directly addresses the "memory wall" mentioned in the speculative decoding research. It is highly maintainable as it is a pure algorithmic improvement to the inference engine.
*   **Feasibility:** Moderate; requires careful handling of the `vLLM` or `llama.cpp` interface.

**Self-Consistency Check:**
Option 2 is superior because it aligns with the "Minimal footprint, maximum leverage" core trait. While Option 1 improves RAG, Option 2 improves the *foundational* inference engine, providing a performance multiplier for all future agentic tasks. It is a "senior engineer" move to optimize the resource layer before adding more complex logic on top.

---

## Idea: KV Cache Eviction Manager (LRU-based)

Implement a `KVCacheManager` class in `workshop_bench/kv_manager.py` that monitors KV cache occupancy and performs Least Recently Used (LRU) eviction for inactive context blocks.

## Why
Current inference cycles suffer from memory bloat during long-running agentic loops. By implementing an LRU eviction policy, we ensure the system remains stable under high-context load without requiring a full re-allocation of the KV cache, which is a common source of latency spikes.

## Implementation Steps
1.  Create `workshop_bench/kv_manager.py` with a `KVCacheManager` class.
2.  Implement `track_usage(block_id)` and `get_eviction_candidate()` methods.
3.  Integrate a hook in the inference loop (in `sam.py` or relevant engine module) to call `track_usage` after every token generation.
4.  Add a threshold check: if `cache_usage > 0.9`, trigger `evict()` on the least recently used block.

## Risk
**Failure Mode:** The eviction logic might accidentally evict a block currently required by the target model for the next token generation (the "thrashing" problem).
**Mitigation:** Implement a "protected" flag for the current active context block, ensuring it is never a candidate for eviction regardless of its LRU status.

## Self-Correction
*Critique:* Simply tracking usage is insufficient if the cache is fragmented.
*Refinement:* Ensure the `KVCacheManager` maintains a mapping of `block_id` to its physical memory offset to allow for contiguous memory management, preventing fragmentation during eviction.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `collections.OrderedDict`).
- [x] Import paths: `from workshop_bench.kv_manager import KVCacheManager`.
- [x] Circular dependencies: None; `kv_manager` is a leaf node in the dependency graph.
- [x] Integrity: `self_check()` will be run post-implementation.

**Confidence Score:** 9/10