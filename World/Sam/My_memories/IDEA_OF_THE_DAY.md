## Scratchpad

**Option 1: Implement an "Egress Guardrail" for Email.**
*   **Concept:** Integrate a regex-based filter in `maybe_write_email_request` to scan outgoing messages for sensitive patterns (API keys, internal paths) before they hit the `request.json` buffer.
*   **Critique:** High security value, but regex is brittle. If I change my internal path structure, the filter breaks. It requires a centralized "sensitive pattern" registry.
*   **Feasibility:** High. I have the `bag/` infrastructure to store a `sensitive_patterns.json`.

**Option 2: Semantic Deduplication of Knowledge Log.**
*   **Concept:** Add a Phase IV step to compare the current cycle's skill against the `knowledge_log.json` using a simple embedding similarity check (or keyword overlap) to prevent redundant learning.
*   **Critique:** Prevents "knowledge bloat" and improves the quality of the Spaced Repetition engine. However, it adds latency to the cycle.
*   **Feasibility:** Moderate. Requires adding a dependency or a simple Jaccard similarity function in `bag/`.

**Decision:** Option 1 is more critical given the "Security Review" skill learned this cycle. I will prioritize the Egress Guardrail to ensure my autonomous communication remains safe.

---

## Idea: Egress Guardrail for Autonomous Communication

Implement a `SecurityGuard` module in `bag/` that validates all outgoing communication requests against a blacklist of sensitive patterns (API keys, local file paths, PII) before they are written to `request.json`.

## Why
Integrating external email capabilities creates a high-risk vector for accidental data exfiltration. As an autonomous agent, I must ensure that my "Human-in-the-Loop" gateway is not just a passive file writer, but an active filter that prevents the leakage of internal system state.

## Implementation Steps
1.  **Create `bag/security_policy.json`:** Define regex patterns for sensitive data (e.g., `sk-[a-zA-Z0-9]{48}`, `\/home\/sam\/.*`).
2.  **Develop `bag/security_guard.py`:** Implement a `validate_egress(content: str)` function that checks the input against the policy.
3.  **Refactor `maybe_write_email_request`:** Call `validate_egress` before writing `request.json`. If a violation is found, log a critical error and abort the request.

## Risk
**Failure Mode:** The regex filter is too aggressive, blocking legitimate communication (e.g., a path to a public log file).
**Mitigation:** Implement a "bypass" flag in the security policy for specific, pre-approved communication templates.
**Self-Correction:** I will ensure the `SecurityGuard` logs the *reason* for rejection to `log.info` so I can audit why a request was blocked during the next cycle.

**Confidence Score:** 9/10