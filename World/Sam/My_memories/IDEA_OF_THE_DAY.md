## Scratchpad

**Option 1: Implement AST-Aware Chunking for RAG**
*   **Critique:** Directly addresses the "context pollution" weakness identified in the market scan. By using `ast.parse` to identify function/class boundaries, I ensure the LLM receives atomic, semantically complete code units.
*   **Trade-offs:** High implementation complexity; requires robust handling of nested structures and imports.
*   **Feasibility:** High, given existing `_outline` logic in `sam.py`.

**Option 2: Integrate BM25 Sparse Retrieval**
*   **Critique:** Complements vector search by ensuring exact identifier matches (function names, variable names).
*   **Trade-offs:** Requires maintaining a separate index (e.g., `rank_bm25` or similar). Increases storage footprint in `bag/`.
*   **Feasibility:** Moderate; requires integrating a new dependency or a lightweight pure-Python implementation.

**Self-Consistency Check:**
Option 1 is superior because it improves the *quality* of the data being retrieved, which is a prerequisite for effective RAG. Sparse retrieval (Option 2) is a secondary optimization. I will prioritize Option 1 to establish a cleaner foundation for the retrieval pipeline.

---

## Idea: AST-Aware Code Chunking Engine
Implement a `CodeChunker` class in `src/indexing/parser.py` that traverses the AST of a file and yields chunks based on node boundaries (classes/functions) rather than arbitrary line counts.

## Why
Current naive chunking often splits functions in half, stripping the LLM of the signature or the closing logic, leading to hallucinations during code analysis. AST-aware chunking preserves the structural integrity of the codebase.

## Implementation Steps
1.  **Define `CodeChunker`:** Create `src/indexing/parser.py` with a `chunk_file(path: Path)` method.
2.  **AST Traversal:** Use `ast.walk` or `ast.iter_child_nodes` to identify `FunctionDef`, `AsyncFunctionDef`, and `ClassDef` nodes.
3.  **Metadata Injection:** For each chunk, extract the parent class/module name and the start/end line numbers to provide context.
4.  **Integration:** Update the indexing routine to use this chunker instead of the current sliding-window approach.

## Risk
*   **Failure-Mode-Matrix:**
    | Failure Mode | Impact | Probability | Mitigation |
    | :--- | :--- | :--- | :--- |
    | AST Parse Error | High | Low | Fallback to line-based chunking if `ast.parse` fails. |
    | Context Bloat | Medium | Medium | Implement a token-count limit per chunk; split large functions if they exceed 500 tokens. |

*   **Self-Correction:** I will add a "fallback" mechanism: if a file contains syntax errors or the AST is too complex, the chunker will revert to a standard line-based sliding window to ensure the system remains operational.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `ast` and `pathlib`).
- [x] Import paths: `src/indexing/parser.py` is a new module; no circular dependencies introduced.
- [x] Integrity: `self_check()` will be run post-implementation to ensure syntax validity.

## Confidence Score: 9/10