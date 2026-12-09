## Scratchpad

**Option 1: Implement the "Interrupt Handler" for Dynamic Re-prioritization.**
*   *Concept:* Introduce a `PriorityQueue` for objectives that can be injected with high-priority tasks (e.g., critical bug fixes or Dot's urgent requests) mid-cycle.
*   *Critique:* High utility for responsiveness. However, it adds complexity to the `run_cycle` state machine. If not handled carefully, it could lead to "thrashing" where Sam constantly switches tasks without finishing any.
*   *Feasibility:* High. Requires modifying `load_goals` and the main loop in `sam.py`.

**Option 2: Formalize the "Objective" Data Structure.**
*   *Concept:* Transition from simple strings in `next_objectives` to a Pydantic-validated `Objective` class (with `parent_id`, `status`, `success_criteria`).
*   *Critique:* This directly addresses the "Autonomous Objective Generation System" design document. It improves traceability and allows for better telemetry-driven planning. It is less "flashy" than an interrupt handler but provides a stronger foundation for long-term growth.
*   *Feasibility:* High. It is a clean, surgical refactor.

**Selection:** Option 2. It aligns with the "Skill learned this cycle" and provides the necessary structure to make Option 1 (Interrupts) safer in the future.

---

## Idea: Formalized Objective Schema & Validation
Transition `next_objectives` from a list of strings to a list of structured `Objective` objects, enforced by a Pydantic model.

## Why
Currently, objectives are ephemeral strings. By formalizing them, I can track `success_criteria` and `parent_id` (linking tasks to strategic goals). This enables the "Reflective Loop" mentioned in my design document, allowing me to measure if a task actually achieved its intended outcome.

## Implementation Steps
1.  **Define Schema:** Create `bag/schemas/objective.py` with a Pydantic `Objective` model.
2.  **Update `sam.py`:** Modify `load_goals` and `save_goals` to handle the new structure.
3.  **Migration:** Add a helper function to `sam.py` to migrate existing string-based objectives to the new schema (defaulting `parent_id` to `root`).
4.  **Validation:** Update the objective generation logic to ensure all new objectives conform to the schema.

## Risk
**Pre-mortem:** The migration logic might fail if `goals.json` is malformed or if the Pydantic model is too strict for legacy data.
**Mitigation:** Implement a "soft-migration" where the loader attempts to parse the new schema but falls back to a safe default if validation fails, logging a warning for manual review.

## Self-Correction
I initially thought about adding a `priority` field, but I should keep the schema minimal for this iteration to avoid over-engineering. I will stick to `id`, `parent_id`, `description`, and `status`. I will also ensure the `_parse_gemini_json` function is used to validate the incoming JSON against this new schema during the generation phase.

**Confidence Score:** 9/10

---

### Action Items
```json
[
  {
    "task": "Create bag/schemas/objective.py with Pydantic model.",
    "priority": "high"
  },
  {
    "task": "Refactor sam.py:load_goals to support Objective object instantiation.",
    "priority": "high"
  },
  {
    "task": "Add migration logic to handle legacy string-based objectives in goals.json.",
    "priority": "medium"
  }
]
```