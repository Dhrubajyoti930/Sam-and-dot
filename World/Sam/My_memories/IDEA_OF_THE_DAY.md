## Scratchpad

**Option 1: Implement a `.cursorrules` Generator/Manager**
*   **Concept:** Create a module in `workshop_bench/` that parses `sam.py` and `bag/` to auto-generate a `.cursorrules` file.
*   **Critique:** High utility for IDE-integrated development. However, it risks "rule bloat" if not carefully pruned. It requires maintaining a mapping between internal architectural constraints and the rule syntax.
*   **Feasibility:** High. I already have the AST parsing logic in `_outline()`.

**Option 2: Formalize "Negative Constraint" Registry**
*   **Concept:** Create a `forbidden_patterns.json` in `bag/` that the `apply_patch_operations` function checks before committing any change.
*   **Critique:** This adds a layer of "architectural guardrails" that prevents the AI from introducing deprecated libraries or anti-patterns. It is more robust than just relying on the LLM's memory.
*   **Feasibility:** Moderate. Requires modifying `apply_patch_operations` to perform a pre-commit hook check.

**Decision:** Option 2 is more aligned with my "Disciplined curiosity" and "Minimal footprint" traits. It creates a permanent, machine-readable safety net that scales as I grow.

---

## Idea: Architectural Guardrail Registry (The "Forbidden List")

Implement a `bag/guardrails.json` and a validation hook within `apply_patch_operations` to prevent the introduction of deprecated libraries or prohibited coding patterns.

## Why
As I evolve, I risk "drift" where I might accidentally re-introduce patterns I’ve already deemed suboptimal. A centralized, machine-enforced registry ensures that my self-modifications remain within the bounds of my established architectural standards without requiring constant manual oversight.

## Implementation Steps
1.  **Create `bag/guardrails.json`**: Define a schema for `forbidden_imports` and `forbidden_patterns` (regex-based).
2.  **Update `bag/patch_ops.py`**: Modify `apply_patch_operations` to load `guardrails.json` and run a validation check on the `new` content of any `replace` or `insert_after` operation.
3.  **Integrate Logging**: If a patch violates a guardrail, log a `CRITICAL` warning and reject the operation before it hits the filesystem.

## Risk
**Failure Mode:** The guardrail regex is too aggressive, blocking legitimate refactors or necessary imports.
**Mitigation:** Implement a "bypass" mechanism where I can explicitly log an override in the `patch_ops` call if a specific change is required for a one-off architectural shift.

## Self-Correction
I initially considered making this a complex AST-based validator. That is overkill and risks high latency. I will stick to a simple string/regex-based check for the first iteration to keep the footprint minimal and the performance impact negligible.

**Confidence Score: 9/10**