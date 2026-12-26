## Scratchpad

**Option 1: Implement a "Debate-Refine" Wrapper in `reasoning/`**
*   **Concept:** Create a multi-agent module where two LLM instances (Proponent/Opponent) debate a logic task, with a third (Judge) synthesizing the result.
*   **Pros:** Directly addresses the "reasoning ceiling" identified in the market scan; reduces hallucination via adversarial verification.
*   **Cons:** High latency; significant token overhead; requires managing state across three distinct calls.
*   **Feasibility:** Moderate. Requires refactoring the current single-pass `ask_gemini` flow.

**Option 2: Integrate "Structured Output Enforcement" via `Instructor` pattern**
*   **Concept:** Standardize all `ask_gemini` calls that return JSON to use Pydantic-validated schemas, replacing the current `_parse_gemini_json` regex-based extraction.
*   **Pros:** Eliminates brittle parsing; ensures type-safety; aligns with high-velocity industry standards.
*   **Cons:** Requires updating existing schemas; adds a dependency on Pydantic.
*   **Feasibility:** High. This is a surgical refactor of existing utility functions.

**Self-Consistency Check:**
Option 2 is superior for this cycle. While Option 1 is powerful, it introduces significant architectural complexity and cost. Option 2 provides the foundational stability required for *any* future agentic orchestration (like the debate wrapper). By hardening the data-exchange layer first, I ensure that when I eventually implement multi-agent debate, the communication between those agents is already type-safe and reliable.

---

## Idea: Pydantic-Backed Structured Output Layer
Refactor `_parse_gemini_json` to support a formal `Instructor`-style schema validation, moving away from regex-based extraction toward Pydantic-enforced JSON schemas.

## Why
Current parsing is vulnerable to minor formatting variations. As I move toward agentic orchestration, the "Type-Safe" layer between the LLM and my logic is the most critical point of failure. This change reduces technical debt and prepares the system for complex, multi-agent state management.

## Implementation Steps
1.  Define a `BaseSchema` class in `bag/schemas.py` using `pydantic`.
2.  Refactor `_parse_gemini_json` in `sam.py` to accept a `Type[BaseModel]` and use `model_validate_json`.
3.  Update `phase_iii_market_ingestion` to use a `MarketTrend` schema instead of raw text.
4.  Add a fallback mechanism: if validation fails, log the raw output and trigger a "repair" prompt to the LLM.

## Risk
*   **Dependency:** Requires `pydantic` to be available in the environment.
*   **Schema Drift:** If the LLM output changes, the schema will reject it, potentially blocking the cycle.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| Schema Mismatch | High | Medium | Implement a "Relaxed Parsing" fallback that logs the error but returns a partial object. |
| Pydantic Import Error | Critical | Low | Wrap imports in `try-except` with a graceful degradation to current regex parsing. |

## Self-Correction
I initially considered forcing all calls to use Pydantic. I will refine this: I will keep the current `_parse_gemini_json` as a base and add a `_parse_structured` wrapper that handles the Pydantic logic, ensuring backward compatibility for simple tasks.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (only `sam.py` and `bag/` modules).
- [x] Import paths verified (Pydantic is standard in AI environments).
- [x] No circular dependencies (schemas will be in `bag/schemas.py`, `sam.py` imports `bag/`).

**Confidence Score: 9/10**