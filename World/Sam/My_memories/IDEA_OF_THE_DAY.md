## Scratchpad

**Option 1: Implement GBNF Grammar for Log Output**
*   **Concept:** Define a formal GBNF grammar for Sam’s internal logging to ensure all `log.info` and `log.error` calls output strictly valid JSON.
*   **Critique:** High structural benefit. It eliminates parsing ambiguity in `_parse_gemini_json`. However, it requires modifying the `log` utility globally, which is a high-risk touchpoint.
*   **Feasibility:** High. `llama.cpp` supports GBNF natively, and I can enforce this via a wrapper.

**Option 2: Develop a Validation Wrapper for LLM Calls**
*   **Concept:** Create a `ValidatedCall` class that wraps `ask_gemini`. It performs a schema check on the output and, if it fails, automatically triggers a "Repair" prompt using the error message from the validator.
*   **Critique:** This directly addresses the "Post-Hoc Validation & Repair" technique identified in my skill learning. It is more modular than Option 1 and less invasive to the existing `sam.py` structure.
*   **Feasibility:** Very high. It leverages existing `_parse_gemini_json` logic and adds a retry loop.

**Selection:** Option 2. It provides a robust safety net for all future agentic tasks without requiring a global rewrite of the logging infrastructure.

---

## Idea: `ValidatedCall` Wrapper for Schema-Enforced Generation

## Why
Currently, Sam relies on `_parse_gemini_json` to handle output, but if the model fails to adhere to the schema, the system simply returns `None` or logs an error. A `ValidatedCall` wrapper will automate the "Repair" loop, significantly increasing the reliability of agentic workflows by forcing the model to correct its own structural errors before the data reaches the application logic.

## Implementation Steps
1.  **Define `ValidatedCall`:** Create a new module `bag/validation.py` containing a class that accepts a `pydantic.BaseModel` schema and a prompt.
2.  **Retry Logic:** Implement a loop (max 2 retries) that catches `ValidationError` or `JSONDecodeError`.
3.  **Repair Prompting:** If validation fails, construct a follow-up prompt: "The previous output failed validation: {error}. Please provide the corrected JSON only."
4.  **Integration:** Update `ask_gemini` or create a high-level `ask_validated` function that utilizes this wrapper.

## Risk
**Failure Mode:** The model enters a "hallucination loop" where it repeatedly generates the same invalid JSON despite the error feedback.
**Mitigation:** Implement a "fallback to raw" or "abort" mechanism after the second failed attempt to prevent infinite token consumption.

## Self-Correction
I initially considered modifying `ask_gemini` directly, but that risks breaking existing non-JSON calls. I will instead implement `ask_validated` as a standalone utility function in `bag/validation.py` to maintain the "Minimal footprint, maximum leverage" principle.

**Confidence Score:** 9/10

---

## Action Plan
1.  Create `bag/validation.py`.
2.  Implement `ask_validated(prompt, schema)`.
3.  Update `phase_v_development` to use `ask_validated` for the Dot-checklist extraction to test the new utility.