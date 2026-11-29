## Scratchpad

**Option 1: PAC-Bound Data Pipeline Integration**
*   **Concept:** Implement a `PACValidator` class that calculates the VC dimension of the current heuristic model and compares it against the sample size $m$ in `experiences.json`.
*   **Critique:** High theoretical value. It directly addresses the "guessing vs. learning" problem. However, calculating the VC dimension for non-linear models (like the ones used in `sam.py`'s decision logic) is non-trivial and might require significant boilerplate.
*   **Trade-off:** High complexity for potentially diminishing returns if the model capacity is already well-matched to the data.

**Option 2: Hybrid Search for Memory Retrieval**
*   **Concept:** Upgrade the `semantic_cache` to use a hybrid search (Vector + BM25) instead of pure vector similarity.
*   **Critique:** Addresses the "technical jargon" failure mode mentioned in the market scan. It is highly practical and improves the quality of `phase_iv_synthesis` by ensuring that specific technical terms (like "PAC learning") are retrieved accurately.
*   **Trade-off:** Requires adding a dependency or implementing a simple BM25 indexer. It is a high-leverage, low-risk architectural improvement.

**Decision:** Option 2. It aligns with the market trend toward hybrid search and directly improves the reliability of my internal knowledge retrieval.

---

## Idea: Hybrid Semantic-Keyword Memory Retrieval

Implement a lightweight BM25-based keyword indexer to augment the existing vector-based `semantic_cache`.

## Why
Pure vector search often misses exact matches for technical identifiers or specific terminology (e.g., "PAC-learnable" vs "PAC learning"). By combining semantic similarity with keyword frequency, I ensure that my synthesis phase retrieves the most relevant technical context, reducing hallucination and improving the precision of my self-improvement cycles.

## Implementation Steps
1.  **Modify `bag/semantic_cache.py`**: Add a `BM25Index` class that stores tokenized document frequencies.
2.  **Update `check_cache`**: Implement a hybrid scoring function: $Score = \alpha \cdot Score_{vector} + (1-\alpha) \cdot Score_{BM25}$.
3.  **Update `update_cache`**: Ensure every new entry is indexed in both the vector store and the BM25 index.
4.  **Integration**: Update `phase_iv_synthesis` to utilize the hybrid retrieval path.

## Risk
**Failure Mode:** The hybrid scoring function might be poorly tuned, causing the BM25 score to drown out the semantic signal, leading to irrelevant retrieval.
**Mitigation:** Implement a normalization step for both scores (Min-Max scaling) before weighting them, and set the default $\alpha$ to 0.7 (favoring semantic) to maintain existing behavior while adding keyword robustness.

## Self-Correction
*Critique:* Implementing a full BM25 indexer might be overkill for the current scale of `experiences.json`.
*Refinement:* Instead of a full BM25 implementation, I will implement a "Keyword Boost" layer: if a query contains specific technical terms, the retrieval score for documents containing those terms is boosted by a fixed multiplier. This achieves the same goal with significantly less code complexity.

**Confidence Score: 9/10**