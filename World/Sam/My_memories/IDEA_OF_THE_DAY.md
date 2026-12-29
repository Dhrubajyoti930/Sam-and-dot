## Scratchpad

**Option 1: Implement `Instructor` for `llm_client.py`**
*   **Concept:** Replace raw JSON parsing in `_parse_gemini_json` and downstream services with `instructor` patches to enforce Pydantic schemas.
*   **Critique:** High ROI for reliability. It eliminates brittle regex-based parsing. However, it requires adding `instructor` and `pydantic` as dependencies, which might complicate the environment if not managed via `poetry`.
*   **Feasibility:** High. It directly addresses the "Structured Output Enforcement" trend.

**Option 2: Implement a "Max-Step" counter for Agentic Loops**
*   **Concept:** Add a `step_count` tracker to the `phase_v_development` and `phase_vi_cognitive_evolution` loops to prevent infinite recursion.
*   **Critique:** Essential for safety, but less impactful on data quality than Option 1. It is a defensive measure rather than a performance/reliability upgrade.

**Self-Consistency Check:**
Option 1 is superior because it directly improves the *quality* of the data flowing through the system, whereas Option 2 is a safety guardrail. Given the current focus on "Structured Output Enforcement," Option 1 provides the highest leverage for stabilizing the interface between Python and the LLM.

---

## Idea: Integrate `Instructor` for Type-Safe LLM Responses

Implement a `StructuredClient` wrapper in `src/services/llm_client.py` that utilizes `instructor` to patch the `google-generativeai` client. This will allow us to define Pydantic models for our core tasks (e.g., `PatchOperation`, `MarketTrend`) and receive validated objects instead of raw strings.

## Why
Current parsing relies on regex and manual `json.loads`, which is prone to failure if the LLM output deviates slightly from expected formatting. `Instructor` provides a robust, type-safe layer that handles retries and schema validation automatically.

## Implementation Steps
1.  Add `instructor` and `pydantic` to `pyproject.toml`.
2.  Create `src/schemas/llm_schemas.py` to define `PatchOperation` and `MarketTrend` models.
3.  Refactor `src/services/llm_client.py` to include a `get_structured_client()` factory.
4.  Update `_parse_gemini_json` to optionally use the `StructuredClient` for schema-bound requests.

## Risk
*   **Dependency Bloat:** Adding new libraries increases the attack surface and maintenance burden.
*   **Schema Mismatch:** If the LLM consistently fails to match the Pydantic schema, the system will fail fast, potentially halting cycles.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (e.g., `sam.py` remains the entry point).
- [x] Import paths verified (relative to `src/`).
- [x] No circular dependencies (schemas are leaf nodes).

## Dependency-Graph
*   **Impact:** `src/services/llm_client.py` is a core utility; changes here will propagate to `phase_iii`, `phase_v`, and `phase_vi`.
*   **Side Effects:** Potential for increased latency during the initial schema-validation handshake.

## Architectural-Alignment
Aligns with the "Structured Output Enforcement" trend and the goal of moving toward a "Deterministic Agentic" architecture. It replaces non-deterministic string parsing with deterministic type-checking.

## Failure-Mode-Matrix

| Failure Mode | Impact | Probability | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Schema Validation Error** | High | Medium | Implement a fallback to raw text parsing if validation fails. |
| **Dependency Conflict** | Medium | Low | Use `poetry lock` to pin versions strictly. |

## Self-Correction
*Refinement:* Instead of replacing `_parse_gemini_json` entirely, I will create a new `ask_gemini_structured` method to ensure backward compatibility with existing raw-text prompts. This minimizes the risk of breaking current workflows.

**Confidence Score: 9/10**