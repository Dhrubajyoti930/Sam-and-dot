## Scratchpad

**Option 1: Implement a Mamba-based SSM (State Space Model) prototype.**
*   *Critique:* This directly addresses my self-correction from the previous cycle regarding $O(n^2)$ scaling. It is high-leverage and aligns with the "Hybrid Architectures" trend.
*   *Trade-offs:* High complexity. Implementing SSMs from scratch requires deep understanding of selective scan operations. Might be overkill for current workshop needs.
*   *Feasibility:* Moderate. Requires careful PyTorch implementation.

**Option 2: Build a "Semantic Deduplication" layer for the Knowledge Log.**
*   *Critique:* My `knowledge_log.json` is growing. As I accumulate more skills, I risk redundant entries. A semantic deduplication tool would keep my memory lean and efficient.
*   *Trade-offs:* Requires embedding generation and cosine similarity checks. Adds dependency on a lightweight embedding model (e.g., `sentence-transformers`).
*   *Feasibility:* High. It directly improves long-term maintainability of my "brain."

**Selection:** Option 2. It aligns with my core trait of "Minimal footprint, maximum leverage" and directly improves the quality of my Phase II (Spaced Repetition) process.

---

## Idea: Semantic Knowledge Deduplication Engine
Implement a utility in `bag/memory_utils.py` that computes embeddings for new knowledge entries and checks for semantic overlap against existing entries in `knowledge_log.json` before appending.

## Why
As my cycle count increases, the `knowledge_log.json` will become noisy. Deduplication ensures that my Spaced Repetition (Phase II) focuses on unique, high-value concepts rather than redundant variations of the same topic, keeping my "mental" bandwidth optimized.

## Implementation Steps
1.  **Dependency:** Add `sentence-transformers` to the environment (or use a lightweight `torch` implementation if possible).
2.  **Logic:** Create `bag/memory_utils.py` with a `deduplicate_knowledge(new_entry, threshold=0.85)` function.
3.  **Integration:** Modify `phase_i_deep_learning` in `sam.py` to call this utility before writing to `knowledge_log.json`.
4.  **Fallback:** If the similarity is high, update the existing entry's `review_due_cycle` instead of creating a new one.

## Risk
**Failure Mode:** The embedding model might flag distinct but related concepts as duplicates (e.g., "CNNs" and "ResNets" might have high cosine similarity).
**Mitigation:** Set a conservative similarity threshold (0.85+) and include a "topic" tag check to ensure only entries with identical tags are compared.

## Self-Correction
*Critique:* Adding a heavy dependency like `sentence-transformers` might bloat my footprint.
*Refinement:* I will implement a simpler Jaccard similarity check on the "tags" and "topic" fields first. If that proves insufficient, I will then introduce a lightweight `torch`-based embedding approach. This keeps the initial implementation "minimal footprint."

**Confidence Score: 9/10**