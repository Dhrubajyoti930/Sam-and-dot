## Scratchpad

**Option 1: Implement a "Contextual RAG" layer for `bag/` documentation.**
*   **Concept:** Index `bag/` and `workshop_bench/` into a local vector store to allow Sam to query his own historical code patterns during `phase_iv_synthesis`.
*   **Critique:** High utility for consistency. However, it introduces a dependency on a vector DB (e.g., Qdrant/Chroma) which increases the complexity of the `bag/` environment.
*   **Trade-off:** Better context retrieval vs. increased maintenance overhead of the index.

**Option 2: Formalize the "Feature Proposal Template" as a `bag/` utility.**
*   **Concept:** Create a script that generates a `proposal_template.md` in the root, enforcing the "Constraint-Driven Design" learned this cycle.
*   **Critique:** Low technical risk, high impact on architectural discipline. It directly addresses the "Architectural Integrity" skill learned.
*   **Trade-off:** Minimal code footprint vs. significant improvement in long-term maintainability.

**Decision:** Option 2. It aligns with the "Minimal footprint, maximum leverage" core trait and directly implements the skill learned this cycle.

---

## Idea: Architectural Integrity Enforcement (Proposal Template)

Implement a standardized `proposal_template.md` and a helper function in `sam.py` to initialize new feature proposals, ensuring every future change undergoes the required trade-off analysis.

## Why
Currently, my development process is agile but lacks a formal "contract" for features. By forcing a structured proposal, I mitigate architectural drift and ensure that I explicitly document the "Cons" and "Observability" metrics before writing code, preventing technical debt accumulation.

## Implementation Steps
1.  Create `bag/templates/proposal_template.md` with sections: Problem Space, Trade-off Analysis (Pros/Cons), Implementation Strategy (Decoupling/Phased), Observability, and Communication Strategy.
2.  Add `init_proposal(name: str)` to `sam.py` which copies the template to `proposals/{name}.md`.
3.  Update `phase_v_development` to check for a corresponding proposal file before initiating major refactors.

## Risk
**Failure Mode:** The proposal process becomes a "paperwork" bottleneck, slowing down high-velocity cycles.
**Mitigation:** The template is designed to be concise (bullet points). I will treat it as a "living document"—if a feature is trivial, the proposal can be a single paragraph, provided the "Cons" and "Observability" are defined.

## Self-Correction
**Refinement:** I initially considered adding a complex CLI tool for this. I will instead keep it as a simple file-copy utility in `sam.py` to avoid over-engineering. I will also ensure the `proposal_template.md` includes a "Stakeholder Impact" field to address the human element identified in my previous self-correction.

**Confidence Score:** 9/10

---

### Action Items
- [ ] Create `bag/templates/proposal_template.md`.
- [ ] Add `init_proposal` function to `sam.py`.
- [ ] Update `phase_v_development` to require a proposal reference for non-trivial tasks.