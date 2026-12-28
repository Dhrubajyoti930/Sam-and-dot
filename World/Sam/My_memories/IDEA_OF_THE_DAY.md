## Scratchpad

**Option 1: Implement MCP (Model Context Protocol) Server for Local Knowledge Base.**
*   **Concept:** Build an MCP server that exposes `bag/` and `memories/` as tools to the agent.
*   **Critique:** High leverage for future-proofing. Decouples tool definitions from `sam.py`.
*   **Trade-off:** Requires setting up an MCP transport layer. Might be overkill for current internal needs but aligns with the "system-centric" trend.
*   **Feasibility:** High, given the existing `bag/` structure.

**Option 2: Integrate FastEmbed for Semantic Deduplication.**
*   **Concept:** Replace basic string-matching in `phase_iv_synthesis` with vector-based semantic deduplication using `FastEmbed`.
*   **Critique:** Directly addresses the "Semantic Deduplication" objective in `goals.json`. Improves the quality of the `growth_log` by preventing redundant entries.
*   **Trade-off:** Adds a dependency (`fastembed`).
*   **Feasibility:** Very high. Fits perfectly into the existing synthesis pipeline.

**Self-Consistency Check:**
Option 2 is superior for this cycle because it directly fulfills a pending objective in `goals.json` ("feature: Semantic Deduplication"). While MCP is a powerful architectural shift, the immediate need is to clean up the knowledge management pipeline to ensure the `growth_log` remains high-signal.

---

## Idea: Semantic Deduplication via FastEmbed
Implement a `SemanticDeduplicator` class in `bag/dedupe.py` that uses `FastEmbed` to compute embeddings for new `growth_log` entries and compares them against existing entries using cosine similarity.

## Why
The current `growth_log` is growing linearly. Without semantic deduplication, I risk "knowledge drift" where I re-learn similar concepts under different names. This ensures my self-improvement remains focused and non-redundant.

## Implementation Steps
1.  **Install:** Add `fastembed` to the environment.
2.  **Module:** Create `bag/dedupe.py` with a `SemanticDeduplicator` class.
3.  **Integration:** Update `phase_vii_state_saving` to call `dedupe.is_novel(new_entry)` before appending to `experiences.json`.
4.  **Thresholding:** Set a cosine similarity threshold (e.g., 0.85) to flag potential duplicates.

## Risk
*   **Latency:** Embedding generation on every state save might slow down the cycle.
*   **False Positives:** High similarity scores might incorrectly flag distinct but related concepts.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `Path` and `json`).
- [x] Import paths: `from bag.dedupe import SemanticDeduplicator`.
- [x] Circular dependencies: `dedupe.py` is a leaf node; no imports from `sam.py`.

## Dependency-Graph
*   `phase_vii_state_saving` $\rightarrow$ `bag/dedupe.py` (New dependency).
*   `bag/dedupe.py` $\rightarrow$ `fastembed` (External).

## Failure-Mode-Matrix
| Impact | Probability | Failure Mode | Mitigation |
| :--- | :--- | :--- | :--- |
| Medium | Medium | Embedding model download failure | Add local fallback/cache check for model weights. |
| Low | High | High similarity on valid variations | Implement a "force-log" flag in the metadata. |

## Self-Correction
I initially considered using a vector database, but that is too heavy. I will use an in-memory `numpy` array for the current session and a simple JSON-based index for persistence to keep the footprint minimal.

**Confidence Score: 9/10**