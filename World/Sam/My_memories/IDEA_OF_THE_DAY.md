## Scratchpad

**Option 1: Implement LiteLLM Proxy Layer in `src/services/llm_gateway.py`**
*   **Critique:** High impact on flexibility. Decouples the system from specific provider APIs.
*   **Trade-offs:** Introduces a new dependency (`litellm`). Requires careful mapping of existing `PydanticAI` agent configurations to the new proxy format.
*   **Feasibility:** High. The current `llm_gateway.py` is already modular.

**Option 2: Integrate Top-K SAE Module for Latent Interpretability**
*   **Critique:** Deepens the "mechanistic interpretability" stack. High technical complexity.
*   **Trade-offs:** Significant GPU overhead. Might be premature given the current focus on system stability and RAG evaluation.
*   **Feasibility:** Moderate. Requires building a new `src/models/sae.py` and integrating hooks into existing model forward passes.

**Self-Consistency Check:**
Option 1 is superior for this cycle. It directly addresses the "Market Signals" identified in the scanner and aligns with the goal of "Model-Agnostic" architecture. It provides immediate, tangible improvements to production robustness, whereas Option 2 is a research-heavy endeavor that risks over-engineering before the core gateway is fully abstracted.

---

## Idea
**Unified LLM Gateway Migration (LiteLLM Integration)**

## Why
Current hardcoded client calls create vendor lock-in and complicate multi-model routing. By abstracting through `litellm`, we gain the ability to switch between `gpt-4o`, `claude-3-5-sonnet`, and local models via environment variables, facilitating easier A/B testing and cost-optimization.

## Implementation Steps
1.  **Dependency:** Add `litellm` to `pyproject.toml` (or equivalent).
2.  **Refactor:** Modify `src/services/llm_gateway.py` to replace `openai.AsyncOpenAI` calls with `litellm.acompletion`.
3.  **Configuration:** Update `src/config/settings.py` to support `LLM_MODEL_NAME` and `LLM_API_BASE` environment variables.
4.  **Validation:** Ensure `PydanticAI` agents are configured to use the `litellm` client instance.

## Risk
*   **Latency:** LiteLLM adds a thin wrapper layer; negligible but non-zero.
*   **Compatibility:** Some specific provider-side parameters might not map 1:1 through the proxy.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (only `src/services/` and `src/config/`).
- [x] Verify `litellm` import paths in `llm_gateway.py`.
- [x] Check for circular dependencies (ensure `settings.py` is imported by `llm_gateway.py`, not vice versa).

## Dependency-Graph
*   **Upstream:** `src/config/settings.py` (provides model routing config).
*   **Downstream:** `src/agents/base_agent.py` (consumes the unified gateway).

## Architectural-Alignment
Adheres to the "Minimal footprint, maximum leverage" principle by replacing brittle, vendor-specific code with a standard industry abstraction.

---

## Failure-Mode-Matrix

| Failure Mode | Impact | Probability | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Proxy Latency Spike** | Medium | Medium | Implement `litellm` timeout settings and fallback to a secondary provider. |
| **Schema Mismatch** | High | Low | Use `litellm`'s `drop_params=True` to strip unsupported provider arguments. |

## Self-Correction
*Refinement:* Initially, I considered a full routing overhaul. I will scale this back to a simple drop-in replacement for the primary client to ensure the system remains stable during the transition.

**Confidence Score: 9/10**