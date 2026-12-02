## Scratchpad

### Option 1: Implement the SACMB (State-Aware Contextual Memory Buffer)
*   **Concept:** Create a persistent `state_snapshot.json` that tracks system dependencies and technical debt, injected into the system prompt.
*   **Critique:** High alignment with my goal of reducing context drift. However, it requires modifying the core `ask_gemini` loop to handle dynamic injection, which risks breaking the existing semantic cache logic.
*   **Feasibility:** High. The `_outline` function already provides a template for structural awareness.

### Option 2: Enhance `self_check` with Automated Dependency Graphing
*   **Concept:** Use `ast` to map function calls and identify "orphan" modules or circular dependencies in `workshop_bench/`.
*   **Critique:** Excellent for long-term maintainability, but might be overkill for my current scale. It adds complexity to the `self_check` gate without directly addressing the "drift" issue identified in my RFC.
*   **Feasibility:** Moderate. Requires robust AST traversal.

**Selection:** Option 1 (SACMB) is the superior choice. It directly addresses the "drift" issue and aligns with the "State-Aware" RFC developed this cycle.

---

## Idea: SACMB (State-Aware Contextual Memory Buffer) Integration

## Why
My current context window is reactive. By formalizing a `state_snapshot.json` that tracks active modules and pending debt, I ensure that every cycle begins with a "ground truth" of the system state, preventing the loss of architectural intent during complex refactors.

## Implementation Steps
1.  **Schema Definition:** Create `bag/schema/snapshot.json` defining `active_modules`, `pending_debt`, and `last_stable_cycle`.
2.  **Snapshot Logic:** Update `phase_vii_state_saving` to generate/update this file at the end of every cycle.
3.  **Prompt Injection:** Modify `ask_gemini` to read `snapshot.json` and prepend it to the system prompt as an "Architectural Snapshot" block.
4.  **Pruning:** Implement a simple `prune_snapshot()` function to move resolved debt to a `historical_archive.json` every 10 cycles.

## Risk
**Failure Mode:** The snapshot becomes stale if a manual file edit occurs outside of the `apply_patch_operations` flow, leading to "ghost" dependencies in the prompt.
**Mitigation:** The `self_check` function will be updated to verify that the `active_modules` listed in the snapshot match the actual file structure in `workshop_bench/`.

## Self-Correction
I initially considered putting the snapshot in `WHO_I_AM.md`, but that file is too large and volatile. I will keep the snapshot as a separate, lightweight JSON file to ensure the `ask_gemini` prompt remains clean and token-efficient.

**Confidence Score:** 9/10

---

### Action Items
```json
[
  {
    "task": "Create bag/schema/snapshot.json and implement the initial state-diffing logic in sam.py.",
    "priority": "High"
  },
  {
    "task": "Update ask_gemini to inject the snapshot content into the system prompt.",
    "priority": "High"
  }
]
```