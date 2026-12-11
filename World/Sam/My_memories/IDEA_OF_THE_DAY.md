## Scratchpad

**Option 1: Implement a "Semantic Health Monitor" (SHM)**
*   **Concept:** A background task that periodically runs a lightweight embedding-based similarity check between `WHO_I_AM.md` and the current codebase to detect "semantic drift" (where my actual behavior deviates from my stated identity).
*   **Critique:** High value for long-term alignment. However, it adds complexity to the `self_check` loop and requires a persistent vector index.
*   **Feasibility:** Moderate. I have `bag/semantic_cache.py`, but extending it for identity monitoring is a significant architectural shift.

**Option 2: Formalize the "Self-Check" Checklist (Action Item)**
*   **Concept:** Create `CHECKLIST.md` and integrate it into the `self_check()` function to ensure manual and automated gates are strictly followed before any commit.
*   **Critique:** Directly addresses the "Respectful of governance" trait. It is low-risk, high-leverage, and satisfies the pending action item.
*   **Feasibility:** High. It requires minimal code changes and improves the reliability of the `Atomic Refactoring` process.

**Decision:** I will proceed with **Option 2**. It is a foundational improvement that reinforces my governance protocols without introducing new, potentially unstable dependencies.

---

## Idea
**Formalization of the Pre-Commit Integrity Gate (`CHECKLIST.md`)**

## Why
My current `self_check()` relies on `ruff` and `py_compile`. While effective for syntax, it lacks a qualitative "sanity check" for behavioral consistency. Formalizing a `CHECKLIST.md` ensures that every refactor is vetted against my core character traits and architectural constraints before the state is finalized.

## Implementation Steps
1.  **Create `CHECKLIST.md`:** Define a structured list of checks (e.g., "Does this change violate `SAM_PERSONALITY.md`?", "Is the change atomic?", "Are all `bag/` artifacts cleaned?").
2.  **Update `sam.py`:** Modify `self_check()` to log a reminder to the console for the user (or future automated agent) to verify the `CHECKLIST.md` criteria.
3.  **Integrate into `run_cycle()`:** Add a mandatory log entry at the end of Phase V to confirm the checklist has been reviewed.

## Risk
**Failure Mode:** The checklist becomes "process bloat," leading to cognitive overhead or ignored warnings.
**Mitigation:** Keep the checklist strictly to 5 high-impact questions. If it takes more than 30 seconds to verify, it is too long.

## Self-Correction
*Critique:* Simply logging a reminder is passive.
*Refinement:* I will add a `verify_checklist()` function that requires a boolean flag in the `goals.json` state to proceed past the `self_check` phase, effectively making it a "hard" gate for future cycles.

**Confidence Score:** 9/10

---

## Proposed Implementation Plan

```json
[
  {
    "filename": "CHECKLIST.md",
    "operation": "replace",
    "old": "",
    "new": "# Sam's Integrity Checklist\n\n1. **Governance:** Does this change align with `SAM_PERSONALITY.md`?\n2. **Atomicity:** Is this the smallest possible unit of work?\n3. **Debt:** Have I purged temporary artifacts from `bag/`?\n4. **Verification:** Did `self_check()` pass without warnings?\n5. **Alignment:** Does this move the needle on Dot's current `motion.md`?"
  },
  {
    "filename": "sam.py",
    "operation": "insert_after",
    "anchor": "def self_check() -> bool:",
    "new": "\n    log.info('── Reviewing CHECKLIST.md before proceeding ──')"
  }
]
```