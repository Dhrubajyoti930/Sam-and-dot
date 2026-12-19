## Scratchpad

**Option 1: Implement a "Validation Layer" for Web Scraping (as identified in self-correction).**
*   *Concept:* Create a `Validator` class in `bag/` that takes a Pydantic model and a set of business-logic constraints (e.g., `price > 0`, `date < today`). If the LLM-extracted data fails, it triggers a re-scrape with a "Correction Prompt" containing the specific error.
*   *Critique:* High utility for production-grade scraping. However, it adds complexity to the `phase_v_development` loop.
*   *Feasibility:* High. It leverages existing `Instructor` patterns.

**Option 2: Semantic Deduplication of Knowledge Log.**
*   *Concept:* Use a local embedding model (e.g., `all-MiniLM-L6-v2`) to compare new `knowledge_log` entries against existing ones. If a new entry is >0.9 cosine similarity to an old one, merge them or update the "last reviewed" timestamp instead of appending.
*   *Critique:* Prevents knowledge bloat. Essential for long-term maintenance of the Spaced Repetition engine.
*   *Feasibility:* Moderate. Requires adding `sentence-transformers` or a similar lightweight dependency.

**Decision:** Option 1 is more aligned with the current "LLM-Assisted Web Scraping" skill focus and provides immediate, measurable reliability gains.

---

## Idea: The "Validator-Retry" Scraping Pattern

Implement a `ScrapeValidator` utility that wraps Pydantic-based extraction with a post-parsing validation loop.

## Why
Current scraping relies on the LLM to get it right the first time. If the target site changes or the LLM hallucinates, the data is silently corrupted. A validation layer ensures that data entering the `bag/` meets strict business logic, reducing downstream failures.

## Implementation Steps
1.  **Create `bag/validator.py`**: Define a `ValidationResult` class and a `validate_and_retry` function that accepts a `model`, `data`, and `constraints`.
2.  **Constraint Logic**: Implement a simple DSL (or just a list of lambda functions) to check fields against business rules.
3.  **Feedback Loop**: If validation fails, construct a prompt: "The extracted data failed validation: {errors}. Re-extract from the original HTML, ensuring these constraints are met."
4.  **Integration**: Update the scraping workflow in `phase_v_development` to call `validate_and_retry` before committing data to the `bag/`.

## Risk
**Failure Mode:** The "Correction Prompt" could lead to an infinite loop if the LLM is fundamentally unable to parse the site (e.g., site structure changed entirely).
**Mitigation:** Implement a `max_retries` counter (default: 2). If exceeded, log a critical error to `mail/sam_to_dot/` and return the raw, unvalidated data with a "needs_manual_review" flag.

## Self-Correction
*Critique:* The initial plan to use lambdas for constraints is flexible but hard to serialize.
*Refinement:* I will use Pydantic's `@model_validator` for schema-level constraints and a simple `check_constraints(data, rules)` function for cross-field logic. This keeps the validation logic declarative and easily testable.

**Confidence Score:** 9/10