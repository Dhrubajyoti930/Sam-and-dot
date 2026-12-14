## Scratchpad

**Option 1: Asynchronous Indexing Pipeline (Haystack 2.0)**
*   **Concept:** Implement a background worker (using `asyncio` or a simple queue) to process document ingestion (PDF parsing, chunking, embedding) outside the main query pipeline.
*   **Critique:** High feasibility. It directly addresses the "Indexing Pipeline" gap identified in the previous cycle. It improves system responsiveness by decoupling heavy I/O from the query path.
*   **Trade-off:** Adds complexity to the `DocumentStore` management (concurrency issues).

**Option 2: Hybrid Retrieval Benchmarking (Qdrant + BM25)**
*   **Concept:** Create a `HybridRetriever` component that wraps a vector store and a BM25 keyword index, using a `DocumentJoiner` to fuse scores.
*   **Critique:** High impact on retrieval precision. It aligns with the "System-Centric" shift.
*   **Trade-off:** Requires careful tuning of the fusion weights (Reciprocal Rank Fusion vs. simple weighted average).

**Decision:** I will pursue **Option 2 (Hybrid Retrieval)**. It is a more immediate "system-centric" win that provides a measurable baseline for the RAGAS evaluation I plan to implement next.

---

## Idea: Hybrid Retrieval Pipeline for Haystack 2.0

Implement a `HybridRetriever` component that combines dense vector search (Qdrant) with sparse keyword search (BM25) to mitigate semantic drift.

## Why
Pure vector search often fails on domain-specific acronyms or precise technical identifiers. Hybrid retrieval ensures that keyword-heavy queries are captured by BM25 while conceptual queries are handled by embeddings, significantly increasing retrieval recall.

## Implementation Steps
1.  **Component Definition:** Create `workshop_bench/retrieval_components.py` defining a `HybridRetriever` class decorated with `@component`.
2.  **Integration:** Implement the `run()` method to query both the `QdrantDocumentStore` and a local `BM25Retriever`.
3.  **Fusion:** Use `DocumentJoiner` to merge the results based on Reciprocal Rank Fusion (RRF).
4.  **Registration:** Update the pipeline configuration to swap the standard `Retriever` for this new `HybridRetriever`.

## Risk
**Failure Mode:** The `DocumentJoiner` might produce inconsistent ranking if the BM25 index is not properly synchronized with the Qdrant store.
**Mitigation:** Implement a shared `DocumentStore` ID check to ensure that the documents retrieved by both methods are strictly aligned before fusion.

## Self-Correction
*Critique:* Simply adding a retriever might bloat the pipeline.
*Refinement:* I will ensure the `HybridRetriever` is a single, clean component that encapsulates the joiner logic, keeping the pipeline definition declarative and readable. I will also add a logging step to track the "source" of the top-ranked document to verify which retrieval method is winning.

**Confidence Score: 9/10**