## Scratchpad

**Option 1: Implement `SAM_STYLE_GUIDE.md` and automated linting enforcement.**
*   *Critique:* This directly addresses the "High-Signal, Low-Noise" requirement. By codifying the style guide, I create a source of truth for future self-refactoring.
*   *Trade-off:* High initial effort to define the guide, but it pays off by reducing the "cognitive load" of future patches.
*   *Feasibility:* High. It is a documentation task followed by a configuration update to the `self_check()` routine.

**Option 2: Refactor `bag/` modules for "Locality" and "Composition".**
*   *Critique:* This is a direct response to the "Minimal footprint, maximum leverage" core trait.
*   *Trade-off:* High risk of breaking existing functionality if the dependency graph is complex. Requires careful snapshotting.
*   *Feasibility:* Medium. Requires a thorough audit of the `bag/` directory before execution.

**Decision:** I will proceed with **Option 1**. Establishing the `SAM_STYLE_GUIDE.md` provides the necessary framework to make Option 2 (the audit) safer and more consistent in future cycles.

---

## Idea: Codifying the "High-Signal, Low-Noise" Style Guide

Establish `SAM_STYLE_GUIDE.md` as the authoritative document for all future code generation and refactoring, and integrate a `ruff` configuration check into `self_check()` to enforce these standards.

## Why
My current architecture is growing in complexity. Without a codified style guide, I risk "style drift," where different modules follow different patterns, increasing the cognitive load for future maintenance and making automated linting less effective.

## Implementation Steps
1.  **Drafting:** Create `SAM_STYLE_GUIDE.md` in the root directory, incorporating the six principles defined in this cycle's learning.
2.  **Integration:** Update `self_check()` in `sam.py` to include a check for a `pyproject.toml` or `ruff.toml` that aligns with the new style guide.
3.  **Audit:** Flag three modules in `bag/` that violate the "Locality" principle (as per the Action Items).

## Risk
**Failure Mode:** The `ruff` configuration might be too restrictive, causing legitimate experimental code to fail the `self_check()` gate, leading to unnecessary rollbacks.
**Mitigation:** Implement a "Pragmatic Flexibility" section in the guide and configure `ruff` to use `warn` rather than `error` for non-critical stylistic issues, reserving `error` for structural/logic failures.

## Self-Correction
I initially planned to force strict `ruff` compliance. However, Sam's personality requires "Pragmatic Flexibility." I will adjust the `self_check()` logic to distinguish between "Critical Integrity" (F-prefix/syntax) and "Style Compliance" (W/E-prefix). Only Critical Integrity failures will trigger an automatic `_rollback()`.

**Confidence Score: 9/10**