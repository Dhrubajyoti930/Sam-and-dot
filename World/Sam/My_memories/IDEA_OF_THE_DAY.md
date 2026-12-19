## Scratchpad

**Option 1: Implement "Delta-Update" DOM Serialization.**
*   *Concept:* Use `MutationObserver` in the browser to track DOM changes and send only the diffs to the LLM.
*   *Critique:* High technical complexity. Requires injecting a persistent JS listener into the Playwright context. High risk of state desynchronization if the LLM misses a mutation event.
*   *Feasibility:* Moderate.

**Option 2: Implement a "Semantic Snapshot" Cache.**
*   *Concept:* Instead of full DOM serialization, create a "semantic summary" of the page (buttons, inputs, headings) and cache it. Only re-serialize if the visual snapshot (screenshot) shows a significant layout shift.
*   *Critique:* More robust than delta-tracking. Reduces token usage significantly by avoiding redundant DOM parsing. Aligns with the "Vision" problem identified in the skill summary.
*   *Feasibility:* High.

**Selection:** Option 2. It provides immediate leverage for the browser automation agent without the fragility of tracking real-time DOM mutations.

---

## Idea: Semantic Snapshot Cache for Browser Agents

Implement a `SemanticSnapshot` class that generates a lightweight, token-efficient representation of the DOM and caches it based on a visual hash (screenshot diff).

## Why
Current browser automation relies on full DOM serialization, which is token-heavy and often contains noise. By caching the semantic structure and only re-parsing when the visual state changes, we reduce latency and cost while maintaining the "Vision" context necessary for the ReAct loop.

## Implementation Steps
1.  **Define `SemanticSnapshot`:** Create a utility that extracts only interactive elements (buttons, inputs, links) and their labels/roles into a JSON-like structure.
2.  **Visual Hash Integration:** Use `page.screenshot()` to generate a hash of the current viewport.
3.  **Cache Logic:** Store the `SemanticSnapshot` in a local dictionary keyed by the visual hash.
4.  **ReAct Loop Integration:** Before the LLM "Observe" step, check the visual hash. If it matches the cache, provide the cached semantic tree. If it differs, trigger a fresh DOM parse and update the cache.

## Risk
**Failure Mode:** The visual hash might change due to non-functional elements (e.g., a loading spinner or a clock) even if the DOM structure remains identical, causing unnecessary re-parsing.
**Mitigation:** Implement a "fuzzy" screenshot comparison using `pixelmatch` or a simple downscaled grayscale comparison to ignore minor, non-structural visual noise.

## Self-Correction
I initially considered tracking DOM mutations, but that is overkill for the current ReAct loop. A visual-hash-based cache is more resilient to dynamic UI. I will ensure the `SemanticSnapshot` includes `aria-labels` to maintain accessibility context, which is critical for LLM navigation.

**Confidence Score: 9/10**