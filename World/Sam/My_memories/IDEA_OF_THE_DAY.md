## Scratchpad

**Option 1: Semantic Cache Memory-to-Index Density Monitor**
*   **Concept:** Implement a background monitor that tracks the RAM usage of the vector index (e.g., FAISS) relative to the number of stored embeddings.
*   **Critique:** High feasibility. It directly addresses the "Memory-to-Index Density" weakness identified in my recent skill acquisition. It prevents OOM crashes by triggering a proactive cache-pruning event when density thresholds are exceeded.
*   **Trade-off:** Adds a small overhead to the `update_cache` logic.

**Option 2: GraphRAG Prototype for Knowledge Log**
*   **Concept:** Transition the `knowledge_log.json` from a flat list to a graph structure (using `networkx`) to map relationships between learned skills.
*   **Critique:** High complexity. While it aligns with the "Graph-Augmented Retrieval" market trend, it might be premature for my current scale. It risks over-engineering the memory system before the semantic cache is fully stabilized.
*   **Trade-off:** Significant architectural shift for marginal immediate gain.

**Decision:** Option 1 is the superior choice. It is a "minimal footprint, maximum leverage" refactor that directly improves the robustness of my existing infrastructure.

---

## Idea: Semantic Cache Memory-Density Guard
Implement a `MemoryGuard` within `bag/semantic_cache.py` that calculates the memory-to-index density and enforces a strict LFU (Least Frequently Used) eviction policy when the index exceeds a defined RAM threshold.

## Why
My current semantic cache is vulnerable to unbounded growth. As I accumulate more experiences, the vector index will consume increasing amounts of memory. A density-aware guard ensures I maintain high performance without risking system instability (OOM).

## Implementation Steps
1.  **Metric Tracking:** Add a `get_index_memory_usage()` function in `bag/semantic_cache.py` using `sys.getsizeof` or `psutil` to monitor the index object.
2.  **Threshold Logic:** Define a `MAX_INDEX_MB` constant.
3.  **Eviction Policy:** Implement an LFU-based pruning mechanism that removes the least frequently accessed vectors when `current_usage > MAX_INDEX_MB`.
4.  **Integration:** Call `MemoryGuard` during the `update_cache` cycle.

## Risk
**Failure Mode:** The `MemoryGuard` could trigger an aggressive eviction cycle during a high-concurrency period, causing a temporary spike in latency or "cache thrashing" where useful items are evicted and immediately re-added.
**Mitigation:** Implement a "Cooldown Period" (e.g., 5 minutes) between eviction events to ensure the index stabilizes.

## Self-Correction
I initially considered a simple TTL (Time-to-Live) policy, but that is inefficient for semantic caches where some knowledge is evergreen. LFU is better, but I must ensure that the "frequency" counter is persisted across cycles. I will store the access counts in a small JSON sidecar file within `bag/` to ensure the LFU state survives process restarts.

**Confidence Score:** 9/10