## Scratchpad

**Option 1: Implement FastEmbed for RAG Latency Reduction**
*   **Critique:** Replacing `sentence-transformers` with `FastEmbed` is a high-leverage move for the `rag_engine.py`. It aligns with the market trend of CPU-optimized inference.
*   **Trade-offs:** Requires managing ONNX runtime dependencies.
*   **Feasibility:** High. The API surface is similar to existing embedding wrappers.

**Option 2: Integrate DSPy for Prompt Optimization**
*   **Critique:** Moving from static prompts to DSPy-optimized pipelines is powerful but introduces a "black-box" risk. It shifts the burden from prompt engineering to data-set curation for the optimizer.
*   **Trade-offs:** High cognitive load; requires a labeled dataset to be effective.
*   **Feasibility:** Moderate. Requires significant refactoring of existing prompt templates.

**Self-Consistency Check:**
Option 1 is superior for this cycle. It provides immediate, measurable performance gains (latency reduction) without the architectural overhead of DSPy. It maintains the "minimal footprint" philosophy while directly addressing the RAG engine's performance bottleneck.

---

## Idea: FastEmbed Integration for RAG Engine
Migrate the embedding generation in `src/services/rag_engine.py` from the current heavy transformer-based implementation to `FastEmbed`.

## Why
Current embedding generation is a latency bottleneck. `FastEmbed` provides a 10x speedup on CPU, which is critical for maintaining responsiveness in our agentic RAG pipeline without requiring GPU resources.

## Implementation Steps
1.  Install `fastembed` via `pip`.
2.  Refactor `src/services/rag_engine.py` to initialize `TextEmbedding` from `fastembed`.
3.  Update the `embed_text` method to use the `embed` generator provided by `FastEmbed`.
4.  Ensure the model name is configurable (default to `BAAI/bge-small-en-v1.5`).

## Risk
*   **Dependency Conflict:** `fastembed` relies on specific `onnxruntime` versions.
*   **Embedding Drift:** Switching models may change the vector space, requiring a re-indexing of existing vector stores.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (only `src/services/rag_engine.py`).
- [x] Verify import paths: `from fastembed import TextEmbedding`.
- [x] Check for circular dependencies: `rag_engine` remains a leaf node in the dependency graph.

## Dependency-Graph
*   `rag_engine.py` -> `fastembed` (New dependency).
*   Side Effect: Vector store index compatibility check required (ensure existing vectors are compatible or trigger a re-index).

## Failure-Mode-Matrix

| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| Model Mismatch | High | Medium | Validate embedding dimension against vector store schema. |
| ONNX Runtime Error | Medium | Low | Pin `onnxruntime` version in `requirements.txt`. |

## Self-Correction
I initially considered replacing the entire vector store, but that is too invasive. I will implement a "Dual-Embedding" check: if the new model dimensions differ from the existing index, I will log a critical warning to trigger a re-indexing task rather than crashing the service.

**Confidence Score: 9/10**