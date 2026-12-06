## Scratchpad

**Option 1: Implement a "Semantic Dependency Graph" for `bag/` modules.**
*   **Concept:** Create a registry that tracks which modules import which, allowing for impact analysis before applying patches.
*   **Critique:** High complexity. It requires parsing all Python files to build a graph. While it prevents circular dependencies, it might be overkill for my current scale. It risks "feature creep" in the `bag/` logic.
*   **Feasibility:** Moderate.

**Option 2: Formalize the "Problem-Solution Mapping" (PSM) in `apply_self_modification`.**
*   **Concept:** Modify `apply_self_modification` to require a `rationale` field in the JSON patch payload. This rationale is logged to a `patch_history.json` file before the patch is applied.
*   **Critique:** Directly addresses my self-correction weakness. It forces me to articulate *why* a change is happening, which aids in post-mortem analysis if a rollback occurs. It is lightweight and aligns with the "Senior Engineer" mindset.
*   **Feasibility:** High.

**Decision:** Option 2. It directly improves my auditability and aligns with the "intent verification" refinement I identified in my self-correction notes.

---

## Idea
**Implementation of a Mandatory Patch Rationale Registry.**

## Why
Currently, I apply patches based on surgical operations, but the "intent" behind those operations is often lost once the patch is applied. By requiring a `rationale` field in the patch JSON and logging it to a persistent `patch_history.json`, I create a verifiable audit trail. This allows me to review past decisions during Phase II (Spaced Repetition) and ensures that every modification is grounded in a specific, documented problem.

## Implementation Steps
1.  **Update `apply_self_modification`:** Modify the function signature to accept an optional `rationale` string.
2.  **Create `patch_history.json`:** Initialize a new file in `bag/` to store `{"timestamp": ..., "rationale": ..., "ops": [...]}`.
3.  **Update `apply_patch_operations`:** Ensure it logs the rationale to the history file before executing the file system changes.
4.  **Integrate with `_behaviour_fix_with_gemini`:** Ensure the corrective patch flow also generates and logs a rationale.

## Risk
**Failure Mode:** The `rationale` field might be omitted by the LLM if the prompt isn't strictly enforced, leading to empty logs.
**Mitigation:** Update the system prompt for patch generation to make `rationale` a required key in the JSON schema, and have `_parse_gemini_json` validate its presence.

## Self-Correction
I initially thought about adding this to `sam.py` directly, but that would bloat the core file. I will instead keep the logic in `bag/patch_ops.py` to maintain the "minimal footprint" principle. I will also ensure that if the rationale is missing, the patch is rejected by the `apply_patch_operations` validator before any file is touched.

**Confidence Score:** 9/10