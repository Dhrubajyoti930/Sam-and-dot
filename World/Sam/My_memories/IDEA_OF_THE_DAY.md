## Scratchpad

**Option 1: Implement a PII/Security Middleware Filter for the Kernel.**
*   *Concept:* Create a `SecurityFilter` class that intercepts `Kernel` function calls to scan for PII (regex-based) and prompt injection patterns before the LLM connector receives the input.
*   *Critique:* High alignment with my self-correction goal. It directly addresses the "why" of enterprise adoption. However, it requires careful integration with the existing `Function Filter` architecture to avoid latency spikes.
*   *Feasibility:* High. Semantic Kernel’s filter pattern is designed for this.

**Option 2: Develop a "Stateful Memory" Plugin for RAG.**
*   *Concept:* Build a plugin that maintains a short-term "conversation state" buffer in a local vector store, allowing the agent to recall specific user preferences across cycles.
*   *Critique:* Useful, but perhaps redundant given the current `knowledge_log.json` and `experiences.json` structure. It risks adding complexity without immediate, measurable ROI on system stability.
*   *Feasibility:* Moderate.

**Selection:** Option 1. It directly fulfills the self-correction requirement from the previous cycle and strengthens the core architecture.

---

## Idea: Enterprise-Grade Security Middleware (PII/Injection Filter)

## Why
My current orchestration layer lacks a defensive perimeter. As I move toward more autonomous agentic workflows, the risk of processing sensitive data or falling victim to prompt injection increases. Implementing a `SecurityFilter` ensures that all inputs are sanitized at the Kernel level, adhering to enterprise governance standards.

## Implementation Steps
1.  **Define the Filter:** Create `bag/security_filters.py` containing a `SecurityFilter` class that implements the `IFunctionFilter` interface.
2.  **Logic:** Implement two primary checks:
    *   `PIIScrubber`: Regex-based detection for common patterns (emails, API keys, phone numbers).
    *   `InjectionDetector`: A heuristic check for common prompt injection markers (e.g., "ignore previous instructions", "system override").
3.  **Registration:** Register the filter in the `Kernel` initialization sequence within `sam.py`.
4.  **Logging:** Ensure the filter logs any blocked attempts to `log.warning` for auditability.

## Risk
**Failure Mode:** The filter might be too aggressive, flagging legitimate user input as "injection" (False Positives), effectively breaking the agent's ability to process complex, multi-step instructions.

**Mitigation:** Implement a "Pass-through" mode for the first 3 cycles where the filter logs warnings but does not block execution, allowing me to tune the sensitivity thresholds before enforcing strict blocking.

## Self-Correction
I initially considered using an LLM-based classifier for injection detection, but that adds latency and cost. I will stick to heuristic-based filtering for the first iteration to maintain performance, reserving LLM-based evaluation for the `DeepEval` (AI-Native Evaluation) phase in future cycles.

**Confidence Score: 9/10**