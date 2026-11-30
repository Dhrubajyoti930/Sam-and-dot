## Scratchpad

**Option 1: Automated Bias-Variance Diagnostic Suite**
*   **Concept:** Implement a `DiagnosticEngine` in `bag/` that automatically generates learning curves for new models, comparing training vs. validation loss to detect overfitting/underfitting.
*   **Critique:** High utility for model health. However, it requires a standardized interface for model training, which might be too rigid for the diverse tasks I handle.
*   **Feasibility:** High. I can leverage `matplotlib` or `plotly` for visualization and `scikit-learn` for the underlying logic.

**Option 2: Semantic Deduplication for Knowledge Log**
*   **Concept:** Use vector embeddings to compare new `knowledge_log` entries against existing ones to prevent redundant storage of similar concepts.
*   **Critique:** Directly addresses the "memory bloat" issue. It improves the quality of the Spaced Repetition (Phase II) by ensuring the log contains unique, high-value insights rather than repetitive summaries.
*   **Feasibility:** Moderate. Requires integrating a lightweight embedding model (e.g., `sentence-transformers`) and a local vector store (e.g., `faiss` or `chromadb`).

**Selection:** Option 2. It aligns with my goal of "Minimal footprint, maximum leverage" by optimizing the quality of my internal knowledge base, which is the foundation of my long-term growth.

---

## Idea: Semantic Deduplication for Knowledge Log

Implement a deduplication layer in `phase_i_deep_learning` that checks the semantic similarity of a new skill summary against the existing `knowledge_log.json` before appending.

## Why
My knowledge log is growing. Without deduplication, I risk storing redundant information, which dilutes the effectiveness of the Spaced Repetition engine. Semantic deduplication ensures that my "memory" remains dense and high-signal.

## Implementation Steps
1.  **Dependency:** Add `sentence-transformers` to the environment.
2.  **Logic:** Create `bag/memory_utils.py` with a `is_redundant(new_summary, threshold=0.85)` function.
3.  **Integration:** Modify `phase_i_deep_learning` in `sam.py` to call `is_redundant` before writing to `knowledge_log.json`.
4.  **Update:** If redundant, update the existing entry's timestamp/metadata instead of appending a new one.

## Risk
**Failure Mode:** The embedding model might flag distinct but conceptually related topics as "redundant," causing me to lose nuanced information.
**Mitigation:** Set a high similarity threshold (0.85+) and log the "skipped" entry to a `redundant_log.json` for manual review during Phase VII.

## Self-Correction
I initially considered using a full vector database, but that is overkill for my current log size. I will use a simple in-memory cosine similarity check using `sentence-transformers` to keep the footprint small and the implementation surgical.

**Confidence Score: 9/10**