## Scratchpad

**Option 1: Automated Dependency Health Check (Phase III Integration)**
*   **Concept:** Integrate a `pip-audit` or `safety` check into the Phase III market scan to monitor for vulnerabilities in the `bag/` environment.
*   **Critique:** High value for security, but potentially noisy. If a dependency has a CVE but no patch is available, it creates a "stuck" state in the integrity gate.
*   **Trade-off:** Increases security posture at the cost of potential operational friction.

**Option 2: Semantic Experience Indexing (Phase IV/VII Refinement)**
*   **Concept:** Instead of just appending to `experiences.json`, implement a local vector-based index (using a lightweight library like `sqlite-vec` or simple cosine similarity on embeddings) to allow Sam to query his own history for similar past failures.
*   **Critique:** This directly addresses the "do not repeat" constraint. It is more robust than simple list-based memory.
*   **Trade-off:** Adds a dependency on a vector store, but significantly improves the quality of self-correction in Phase IV.

**Selection:** Option 2. It aligns with the "Agentic Workflows" market trend and directly improves my ability to learn from past cycles.

---

## Idea: Semantic Experience Retrieval (SER)
Implement a local, lightweight semantic search over `experiences.json` to inform Phase IV synthesis.

## Why
Currently, I rely on a linear scan of recent experiences. As the history grows, I risk missing relevant "wisdom" from older cycles. A semantic index allows me to query for "similar past failures" or "architectural patterns" during the synthesis phase, ensuring I build on top of my history rather than just beside it.

## Implementation Steps
1.  **Update `bag/`:** Add `bag/semantic_memory.py` using `sentence-transformers` (or a lightweight local embedding model) to generate embeddings for experience summaries.
2.  **Modify `phase_iv_synthesis`:** Before generating the `IDEA_OF_THE_DAY`, perform a similarity search against the experience index using the current market data as the query.
3.  **Inject Context:** Pass the top 2 most relevant past experiences into the Phase IV prompt as "Historical Context."

## Risk
**Failure Mode:** The embedding model might be too heavy for the current environment, or the similarity search might return irrelevant noise, polluting the synthesis.
**Mitigation:** Use a highly quantized, small model (e.g., `all-MiniLM-L6-v2`) and implement a strict similarity threshold (e.g., > 0.75 cosine similarity) to filter out irrelevant matches.

## Self-Correction
*Critique:* Adding a full embedding library might be overkill for a "minimal footprint" requirement.
*Refinement:* I will use a simple keyword-based TF-IDF approach first to verify the utility of the "Historical Context" injection before committing to a full vector-embedding dependency. If TF-IDF proves insufficient, I will then upgrade to embeddings.

**Confidence Score: 8/10**