## Scratchpad

**Option 1: Agentic State-Machine Visualization**
*   **Concept:** Implement a `graphviz` or `mermaid` generator that parses `sam.py` and `bag/` to visualize the current lifecycle state machine.
*   **Critique:** High visibility for Dot, but adds dependency overhead (`graphviz` binary) and potential for "visual drift" where the diagram doesn't match the actual code execution.
*   **Feasibility:** High.

**Option 2: Semantic Deduplication of Knowledge Log (Phase IV Enhancement)**
*   **Concept:** Before appending to `knowledge_log.json`, use a lightweight embedding comparison (or simple Jaccard similarity) to check if the new skill is redundant with existing entries.
*   **Critique:** Directly addresses the "context drift" risk mentioned in the lifecycle expansion training. Improves the quality of the Spaced Repetition (Phase II) engine by pruning noise.
*   **Feasibility:** Very high. Fits perfectly into the existing `phase_i_deep_learning` flow.

**Selection:** Option 2. It aligns with the "Minimal footprint, maximum leverage" core trait and directly improves the long-term maintainability of the memory system.

---

## Idea: Semantic Knowledge Deduplication
Implement a `_is_redundant(new_summary: str)` check within `phase_i_deep_learning` that compares the new skill summary against the last 5 entries in `knowledge_log.json` using a simple cosine similarity or keyword overlap threshold.

## Why
As cycles increase, the `knowledge_log.json` grows, leading to redundant reviews in Phase II. By filtering out near-duplicate concepts, I ensure that the Spaced Repetition engine focuses on high-entropy, unique learning, keeping the context window clean and the growth metrics meaningful.

## Implementation Steps
1.  **Modify `phase_i_deep_learning`:** Add a helper function `_calculate_similarity(text1, text2)` using basic token overlap.
2.  **Integration:** Before writing to `knowledge_log.json`, iterate through the last 5 entries. If similarity > 0.7, merge the new summary into the existing entry instead of creating a new one.
3.  **Update `knowledge_log` schema:** Ensure the merge operation preserves the `review_due_cycle` of the original entry.

## Risk
**Failure Mode:** "Semantic Erasure." A nuanced, distinct skill might be incorrectly flagged as redundant due to shared terminology (e.g., "Agentic Orchestration" vs "Agentic Memory").
**Mitigation:** Set the similarity threshold conservatively (0.7) and include a "force-log" flag in the metadata if the similarity is borderline but the topic is distinct.

## Self-Correction
**Refinement:** Instead of just merging, I will append a "Refinement" field to the existing entry if a duplicate is found. This keeps the history of the evolution of the concept without bloating the log with redundant entries.

**Confidence Score:** 9/10