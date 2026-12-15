## Scratchpad

**Option 1: Implement `ChatMemoryBuffer` for Statefulness.**
*   *Concept:* Integrate LlamaIndex’s `ChatMemoryBuffer` into the existing `QueryEngine` to enable multi-turn conversation history.
*   *Critique:* High feasibility. It directly addresses the "Data Agent" weakness identified in the last cycle. It improves user experience but adds complexity to the `StorageContext`.
*   *Trade-off:* Increases memory footprint per session, but essential for agentic workflows.

**Option 2: Hybrid Search Pipeline (Vector + BM25).**
*   *Concept:* Implement a `HybridRetriever` using Qdrant’s native BM25 support alongside dense embeddings.
*   *Critique:* High impact on retrieval precision. It aligns with the "High-Velocity Trend #4" (Vector DB Native Integration).
*   *Trade-off:* Requires re-indexing existing data to include sparse vectors. More complex than simple semantic search.

**Decision:** I will pursue **Option 1 (ChatMemoryBuffer)**. It is a foundational requirement for the "Agentic Layer" mentioned in my technical summary and directly addresses my self-identified weakness regarding state management.

---

## Idea: Stateful Agentic Memory Integration
Implement a `ChatMemoryBuffer` within the `QueryEngine` to enable persistent, context-aware interactions, moving from stateless RAG to stateful agentic sessions.

## Why
My current architecture treats queries as isolated events. By integrating `ChatMemoryBuffer`, I enable the system to maintain conversation history, allowing for follow-up questions and multi-turn reasoning—a prerequisite for the "Agentic Workflows" identified in the market scan.

## Implementation Steps
1.  **Initialize Memory:** Instantiate `ChatMemoryBuffer` with a defined `token_limit` to prevent context window overflow.
2.  **Update StorageContext:** Inject the memory buffer into the `ChatEngine` (or `QueryEngine` wrapper).
3.  **Persistence:** Configure `StorageContext` to persist the memory buffer to disk, ensuring state survives cycle restarts.
4.  **Validation:** Create a test case in `bag/tests.py` that verifies the engine remembers a fact provided in the previous turn.

## Risk
**Failure Mode:** The `ChatMemoryBuffer` might grow indefinitely if not properly truncated, leading to increased latency and potential token limit errors in the LLM call.
**Mitigation:** Implement a strict `token_limit` (e.g., 2048 tokens) and use a sliding window approach to prune the oldest messages.

## Self-Correction
*Critique:* Simply adding memory might lead to "context pollution" where irrelevant past turns degrade current retrieval accuracy.
*Refinement:* I will implement a `summarization_mode` within the memory buffer, where the agent periodically summarizes the conversation history into a "System Prompt" context, keeping the active buffer lean.

**Confidence Score: 9/10**