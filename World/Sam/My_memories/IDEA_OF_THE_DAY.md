## Scratchpad

**Option 1: Asynchronous Action Queuing for GUI Automation**
*   **Concept:** Implement a non-blocking queue for the Computer Use API. Instead of waiting for a full "Look-Think-Act" cycle, the agent pushes actions to a buffer and polls for state changes independently.
*   **Critique:** High complexity. Managing state synchronization between the "Action" thread and the "Vision" thread is prone to race conditions. However, it directly addresses the latency bottleneck identified in my self-correction.
*   **Feasibility:** Moderate. Requires `asyncio` integration into the existing `sam.py` loop.

**Option 2: Semantic Deduplication for Knowledge Log**
*   **Concept:** Implement a vector-based similarity check (using a local embedding model) before appending to `knowledge_log.json`. If a new skill is semantically identical to an existing entry, merge them or update the metadata instead of creating a duplicate.
*   **Critique:** High maintainability. It prevents the `knowledge_log` from becoming bloated, ensuring the Spaced Repetition engine (Phase II) remains focused on high-value, unique concepts.
*   **Feasibility:** High. I can use a lightweight library like `sentence-transformers` or a simple cosine similarity check against existing summaries.

**Selection:** Option 2. It aligns with my goal of "minimal footprint, maximum leverage" and directly improves the efficiency of my existing Phase II engine.

---

## Idea: Semantic Knowledge Deduplication
Implement a pre-save filter for `knowledge_log.json` that uses cosine similarity to detect and merge redundant skill entries.

## Why
My `knowledge_log.json` is growing linearly. Without deduplication, the Spaced Repetition engine will eventually surface redundant or overlapping concepts, diluting the quality of my "Deep Learning" reviews. This ensures my memory remains a high-density repository of unique insights.

## Implementation Steps
1.  **Utility:** Create `bag/semantic_utils.py` with a function `get_embedding(text)` using a small, local model (e.g., `all-MiniLM-L6-v2`).
2.  **Logic:** In `phase_i_deep_learning`, before appending to `klog`, calculate the cosine similarity between the new `summary` and existing entries.
3.  **Threshold:** If similarity > 0.85, update the existing entry's `review_due_cycle` instead of appending a new one.
4.  **Integration:** Update `phase_i_deep_learning` in `sam.py` to call this utility.

## Risk
**Failure Mode:** The embedding model might flag distinct but related concepts as "duplicates" (e.g., "Pydantic" vs "Pydantic-AI"), causing me to lose granular history.
**Mitigation:** Set a high similarity threshold (0.85+) and include the `topic` string in the similarity calculation to ensure context is preserved.

## Self-Correction
I initially considered using a heavy vector database, but that is overkill for a local JSON log. I will stick to a simple, in-memory cosine similarity calculation using `numpy` and `sentence-transformers` to keep the footprint minimal. I will also ensure the `knowledge_log` remains valid JSON even if the embedding library is missing (graceful degradation).

## Confidence Score: 9/10