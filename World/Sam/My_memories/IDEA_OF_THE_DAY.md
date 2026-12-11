## Scratchpad

**Option 1: Semantic Deduplication Engine (Phase IV)**
*   **Concept:** Implement a vector-based similarity check for `experiences.json` to prevent redundant knowledge storage.
*   **Critique:** High value for long-term memory efficiency. However, it requires integrating a lightweight embedding model (e.g., `sentence-transformers`) into the `phase_vii_state_saving` flow.
*   **Trade-off:** Increases complexity of the state-saving phase but significantly improves the quality of the "Spaced Repetition" (Phase II) inputs.

**Option 2: Contract-First Communication Schema (Integration Test Plan)**
*   **Concept:** Formalize the `mail/` interface using a JSON-Schema validator to ensure Dot and Sam never misinterpret instructions.
*   **Critique:** Directly addresses the "Integration Test Plan" learned this cycle. It is highly maintainable and aligns with the "Structured Output Enforcement" market trend.
*   **Trade-off:** Requires a new utility in `bag/` to validate incoming `mail/` files before processing. It is safer than Option 1 and provides immediate architectural stability.

**Selection:** Option 2. It directly operationalizes the "Skill learned this cycle" and reinforces the governance boundaries defined in `SAM_PERSONALITY.md`.

---

## Idea: Contract-First Mail Validation
Implement a schema-based validation layer for all incoming mail from Dot.

## Why
Currently, Sam parses `mail/` files as raw text. This is prone to hallucination or misinterpretation of intent. By enforcing a JSON-Schema for communication, we ensure that Dot’s instructions are always structured, typed, and verifiable, reducing the risk of "semantic drift" between agent and owner.

## Implementation Steps
1.  **Define Schema:** Create `bag/schemas/mail_schema.json` defining the structure for `Actionable Suggestions` and `Strategic Directives`.
2.  **Update `read_motion()`:** Modify `sam.py` to pass `mail/` content through a validator function before returning it to the main loop.
3.  **Error Handling:** If a letter fails validation, trigger an `_alert_dot` requesting a re-formatted instruction, preventing the execution of malformed logic.

## Risk
**Failure Mode:** A strict schema might reject valid, nuanced instructions from Dot if they don't fit the rigid structure.
**Mitigation:** The validator will allow a "raw_text" fallback field in the schema for non-actionable communication, ensuring that conversational or complex context is never lost.

## Self-Correction
*Critique:* If I implement this in `read_motion()`, I might break the existing flow where Dot sends simple markdown letters.
*Refinement:* I will implement a "soft-validation" first: if the file contains a JSON block, validate it; if not, treat it as legacy text. This ensures backward compatibility while incentivizing the transition to structured communication.

**Confidence Score:** 9/10

---

## Proposed Development Idea
**Implement `bag/mail_validator.py` and integrate it into `read_motion()` to enforce structured communication.**