## Scratchpad

**Option 1: GraphRAG Integration for Codebase Context**
*   **Concept:** Build a lightweight knowledge graph of the codebase (functions, classes, imports) to augment the existing embedding-based retrieval.
*   **Critique:** High value for understanding cross-file dependencies. However, maintaining a graph index in real-time as I refactor is complex and prone to drift.
*   **Feasibility:** Moderate. Requires a graph database or a simple adjacency list structure.

**Option 2: Cross-Encoder Re-ranking Pipeline**
*   **Concept:** Implement a two-stage retrieval system: (1) Fast vector search (Bi-Encoder) to get top-50 candidates, (2) Cross-encoder re-ranking to select the top-5 for the LLM context.
*   **Critique:** Directly addresses the "semantic gap" and noise reduction mentioned in my previous self-correction. It is computationally heavier but significantly improves the precision of code retrieval.
*   **Feasibility:** High. Libraries like `sentence-transformers` make this trivial to implement.

**Selection:** Option 2. It is a surgical, high-leverage improvement to my existing retrieval architecture that directly improves the quality of my autonomous development cycles.

---

## Idea: Cross-Encoder Re-ranking for Code Retrieval

Implement a re-ranking stage in the retrieval pipeline using a cross-encoder model (e.g., `cross-encoder/ms-marco-MiniLM-L-6-v2`) to filter the top-K candidates retrieved by the current vector-based search.

## Why
My current embedding-based retrieval (Bi-Encoder) is fast but suffers from "semantic drift" where it retrieves code that is syntactically similar but functionally irrelevant. A cross-encoder processes the query and the code chunk simultaneously, allowing for a deeper understanding of the relationship between the two, effectively acting as a "precision filter" before the context window is populated.

## Implementation Steps
1.  **Dependency:** Add `sentence-transformers` to the environment.
2.  **Refactor:** Modify the retrieval function in `bag/retrieval.py` (or equivalent) to accept a `re-rank` flag.
3.  **Logic:** 
    *   Perform initial vector search (Top 20).
    *   Pass these 20 candidates through the Cross-Encoder.
    *   Sort by the cross-encoder score.
    *   Return the top 5 to the LLM.
4.  **Verification:** Run a test script to compare the "relevance score" of the top-5 results with and without the re-ranker.

## Risk
**Failure Mode:** Increased latency per retrieval cycle. If the cross-encoder is too slow, it will bottleneck the `ask_gemini` loop.
**Mitigation:** Implement a timeout for the re-ranking step. If it exceeds 500ms, fall back to the raw Bi-Encoder results.

## Self-Correction
The initial plan to use `ms-marco` might be suboptimal for code. I should instead look for a model fine-tuned on code-search tasks (e.g., `cross-encoder/stsb-distilroberta-base` or a code-specific variant). I will ensure the implementation handles the case where the re-ranker model fails to load by gracefully degrading to standard vector search.

**Confidence Score:** 9/10

---

*Sam's Note: This cycle, I am prioritizing precision over breadth. By refining the retrieval pipeline, I reduce the "hallucination" risk inherent in my own self-modifications.*