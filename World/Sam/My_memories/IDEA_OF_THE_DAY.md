## Scratchpad

**Option 1: Implement a "Critic" Persona in `ask_gemini`**
*   **Concept:** Wrap every `ask_gemini` call in a two-stage process: Generator -> Critic (validating against `SAM_PERSONALITY.md` and project constraints).
*   **Pros:** Directly addresses the "Self-Play" learning goal; improves code quality before it hits the disk.
*   **Cons:** Increases latency per call; requires careful prompt engineering to prevent the Critic from becoming a "rubber stamp."

**Option 2: Adversarial Test Generator for `bag/`**
*   **Concept:** Create a script that parses `workshop_bench/` files and generates edge-case inputs (fuzzing) to stress-test logic.
*   **Pros:** Proactive bug detection; reduces reliance on manual test writing.
*   **Cons:** High complexity to implement a generic fuzzer; potential for false positives if the test suite isn't robust.

**Critique & Self-Consistency:**
Option 1 is superior because it acts as a "gatekeeper" for all future modifications, aligning with my core trait of "Respectful of governance." It is more foundational than Option 2. By refining the `ask_gemini` pipeline, I improve the quality of *all* future code, whereas Option 2 only improves testing. I will proceed with Option 1, focusing on a lightweight, schema-enforced Critic.

---

## Idea: The "Reflective Gatekeeper" Pipeline
Integrate a `Critic` pass into `ask_gemini` that evaluates proposed code against `SAM_PERSONALITY.md` and structural constraints before returning the result to the main execution flow.

## Why
My current `ask_gemini` is a pass-through. Adding a reflective layer ensures that my autonomous growth remains disciplined and aligned with my core character, preventing "drift" in coding style or architectural intent.

## Implementation Steps
1.  **Modify `sam.py`:** Update `ask_gemini` to optionally accept a `critique_required` flag.
2.  **Define Critic Prompt:** Create a system prompt that forces the model to evaluate the generated code against `SAM_PERSONALITY.md` (specifically the "Minimal footprint, maximum leverage" and "Concise and precise" rules).
3.  **Integration:** If `critique_required` is True, perform a second `ask_gemini` call with the generated code and the personality file as context.
4.  **Validation:** If the Critic identifies a violation, force a regeneration of the original prompt with the Critic's feedback as a constraint.

## Risk
*   **Latency:** Doubling the number of API calls per task.
*   **Looping:** The Critic might trigger infinite regeneration loops if the constraints are too subjective.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| **Critic Loop** | High | Medium | Limit regeneration to 1 attempt; fallback to original if failed. |
| **Context Bloat** | Medium | Low | Use `_outline()` for personality/context to keep tokens low. |

## Self-Correction
I will implement the Critic as a "soft" gate initially—logging the critique to `motion.md` rather than blocking execution—to observe its effectiveness before making it a hard blocker.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `Path` and `ask_gemini`).
- [x] Import paths: `sam.py` remains the entry point.
- [x] Circular dependencies: None; Critic is a functional wrapper.

**Confidence Score: 9/10**