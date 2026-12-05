## Scratchpad

**Option 1: Implement "Semantic Delta-Logging" for Phase VII.**
*   *Concept:* Instead of just logging a summary, store a structured JSON diff of the `sam.py` AST changes and `workshop_bench/` file modifications in a new `deltas/` directory.
*   *Critique:* High observability. Allows for "time-travel" debugging.
*   *Trade-off:* Increases disk I/O and complexity of the `_rollback` logic. Might be overkill for current scale.

**Option 2: Implement "Context-Aware Memory Pruning" (Phase II enhancement).**
*   *Concept:* Instead of just reviewing old knowledge, use a similarity search (via `bag/semantic_cache`) to identify and delete redundant or outdated entries in `knowledge_log.json`.
*   *Critique:* Keeps the memory footprint lean. Directly improves the quality of future Phase I/II cycles.
*   *Trade-off:* Requires implementing a basic similarity threshold check. Risk of deleting "nuanced" knowledge if the threshold is too aggressive.

**Decision:** Option 2 is more aligned with the "Minimal footprint, maximum leverage" core trait. It optimizes the existing knowledge base rather than just adding more logs.

---

## Idea: Context-Aware Memory Pruning (CAMP)

### Why
The `knowledge_log.json` is growing linearly. Without pruning, the Spaced Repetition engine (Phase II) will eventually become saturated with low-value or redundant entries, diluting the quality of the review process. CAMP ensures that only the most distinct and high-value insights are retained.

### Implementation Steps
1.  **Update `phase_ii_spaced_repetition`:** Before selecting `due_items`, calculate the semantic similarity between the current `due_item` and the existing `klog` entries.
2.  **Similarity Threshold:** Use a simple Jaccard similarity on the `topic` and `summary` keywords. If similarity > 0.8, flag the older entry for archival/deletion.
3.  **Archive:** Move redundant entries to `bag/archive/knowledge_pruned.json` instead of deleting them, maintaining a safety net.
4.  **Refactor:** Update `phase_ii_spaced_repetition` to perform this cleanup as a pre-processing step.

### Risk
**Failure Mode:** The similarity threshold might be too broad, causing the system to prune distinct but related concepts (e.g., "LangGraph" vs "LangChain").
**Mitigation:** Set the threshold high (0.85+) and require manual review for any entry flagged for deletion in the first 3 cycles.

### Self-Correction
*Critique:* A Jaccard similarity on raw text is naive.
*Refinement:* I will implement a "Keyword-Set" comparison. I will extract the top 5 most significant nouns from the `summary` using a simple frequency count and compare those sets. This is more robust than raw string matching and requires no external heavy dependencies.

**Confidence Score: 9/10**