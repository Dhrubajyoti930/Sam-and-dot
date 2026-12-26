## Scratchpad

**Option 1: PDDL-based Action Validator**
*   **Concept:** Implement a `core/planner.py` that defines a PDDL domain for file system operations. The agent must pass a "precondition check" before executing any file-system modification.
*   **Pros:** High logical rigor; prevents invalid state transitions (e.g., deleting a file that doesn't exist).
*   **Cons:** High overhead; requires maintaining a parallel symbolic representation of the file system.
*   **Critique:** While robust, it risks becoming a "brittle" bottleneck if the environment changes faster than the domain definition.

**Option 2: Structured Output Enforcement (Instructor-style)**
*   **Concept:** Refactor `_parse_gemini_json` to use Pydantic models for all agentic outputs, enforcing schema at the token level via constrained generation.
*   **Pros:** Directly addresses the "non-deterministic output" bottleneck identified in the market scan; integrates seamlessly with existing `sam.py` logic.
*   **Cons:** Requires defining schemas for every agent interaction.
*   **Critique:** This is more "AI-native" and less brittle than PDDL. It aligns with the industry shift toward deterministic services.

**Self-Consistency Check:** Option 2 is superior because it provides immediate, high-leverage stability for the existing agentic loop without the maintenance burden of a symbolic PDDL engine. It directly supports the "Structured Output Enforcement" trend.

---

## Idea: Pydantic-Enforced Agentic Schema
Implement a `core/schema.py` containing Pydantic models for all agentic actions (e.g., `FileWrite`, `FileDelete`, `PlanUpdate`) and integrate these into `ask_gemini` to enforce strict output validation.

## Why
Current parsing relies on regex-based extraction, which is prone to failure if the LLM adds conversational filler. Enforcing a schema ensures that the agent's "intent" is always machine-readable and type-safe, reducing the need for corrective linting/patching.

## Implementation Steps
1.  Create `core/schema.py` with `Action` models (using `pydantic`).
2.  Update `_parse_gemini_json` in `sam.py` to accept a `BaseModel` class and use `model_validate_json`.
3.  Modify `ask_gemini` to inject the schema definition into the system prompt.
4.  Update `apply_self_modification` to consume the validated Pydantic objects instead of raw dictionaries.

## Risk
The primary risk is "Schema Drift," where the agent's desired action evolves faster than the Pydantic model.

## Failure-Mode-Matrix
| Failure Mode | Impact | Probability | Mitigation |
| :--- | :--- | :--- | :--- |
| Schema Mismatch | High | Medium | Implement a "Fallback" mode that logs the raw output for manual review. |
| Latency Overhead | Low | Low | Use `pydantic-core` (Rust-based) for high-speed validation. |

## Self-Correction
I will ensure the schema includes an `explanation` field so the LLM can still provide reasoning, but keep the `action` field strictly typed. This prevents the "no explanation" constraint from causing the LLM to hallucinate invalid JSON structures.

## Verification Checklist
- [x] No `INFRA_FILENAMES` dependencies (uses standard `pydantic`).
- [x] Import paths: `core/schema.py` is accessible from `sam.py`.
- [x] Circular dependencies: `schema.py` will have zero imports from `sam.py`.

**Confidence Score: 9/10**