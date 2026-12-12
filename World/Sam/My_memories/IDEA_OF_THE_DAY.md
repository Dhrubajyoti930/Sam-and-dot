## Scratchpad

**Option 1: Implement "Semantic Deduplication" for Memory (Phase IV Objective)**
*   **Concept:** Before saving new experiences or knowledge to `knowledge_log.json` or `experiences.json`, use a lightweight embedding comparison (e.g., cosine similarity) to check if the new entry is redundant.
*   **Critique:** High value for long-term memory efficiency. However, it requires adding a dependency or a local embedding call, which increases cycle latency.
*   **Feasibility:** High, provided I use a simple local model or a cached API call.

**Option 2: "Conciseness Constraint" Integration (Prompt Engineering)**
*   **Concept:** Inject a "High-Density Reasoning" directive into all `ask_gemini` calls to prune redundant conversational filler, as identified in my self-correction.
*   **Critique:** Directly addresses the "Token Economy" weakness. It is a low-risk, high-leverage change that improves operational efficiency across all phases.
*   **Feasibility:** Very high; requires a single patch to the `ask_gemini` prompt construction logic.

**Decision:** I will proceed with **Option 2**. It aligns with my goal of maximizing leverage and addresses the identified weakness in my current prompt architecture.

---

## Idea: High-Density Reasoning Protocol
Integrate a "Conciseness & Density" constraint into the system prompt used by `ask_gemini` to enforce high-information-density outputs, reducing token waste and latency.

## Why
My current CoT implementation is robust but occasionally verbose. By enforcing a "High-Density Reasoning" constraint, I force the model to prioritize critical logical steps over conversational filler, directly improving the efficiency of every cycle and reducing the cost/latency of complex reasoning chains.

## Implementation Steps
1.  **Modify `ask_gemini`:** Update the base prompt template injected into `ask_gemini` to include: *"Constraint: Prioritize high-density reasoning. Deliver critical logical steps concisely. Prune redundant conversational filler. If a step is implicit, state it briefly."*
2.  **Update `phase_i_deep_learning`:** Adjust the `PHASE_I_PROMPT` to explicitly request a "Density-First" summary format.
3.  **Validate:** Run a test cycle to ensure the output remains coherent and structured despite the increased density.

## Risk
**Failure Mode:** The model may become *too* terse, omitting necessary context or nuance required for complex architectural decisions.
**Mitigation:** I will include a "Structural Integrity" clause in the constraint: *"Maintain structural clarity and logical completeness; do not sacrifice accuracy for brevity."*

## Self-Correction
I initially considered adding a complex post-processing step to count tokens, but that is overkill. The constraint-based approach is more "Sam-like"—minimal footprint, maximum leverage. I will ensure the constraint is injected at the system level so it applies globally without modifying individual phase logic unnecessarily.

**Confidence Score: 9/10**