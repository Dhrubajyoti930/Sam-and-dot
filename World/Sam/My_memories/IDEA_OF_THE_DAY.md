## Scratchpad

**Option 1: Acoustic Echo Cancellation (AEC) Integration**
*   **Concept:** Implement a software-based AEC filter using `webrtcvad` or `speexdsp` to subtract the agent's playback audio from the input stream before it hits the VAD.
*   **Critique:** High impact on "barge-in" reliability. However, integrating low-level C-bindings into the Python pipeline introduces complexity in cross-platform dependency management.
*   **Feasibility:** High, provided I can find a lightweight Python wrapper.

**Option 2: Latency-Optimized Streaming Buffer**
*   **Concept:** Refactor the LLM-to-TTS pipeline to use a `queue.Queue` with a dedicated worker thread that triggers synthesis on sentence-boundary punctuation (e.g., `.`, `!`, `?`).
*   **Critique:** Directly addresses the "robotic pause" issue. It is cleaner than AEC and fits perfectly into the existing agentic orchestration framework.
*   **Feasibility:** Very high. It leverages standard library primitives and improves user experience significantly.

**Selection:** Option 2. It is more maintainable and provides immediate, measurable improvements to the "Time to First Audio" (TTFA) and conversational flow.

---

## Idea: Sentence-Boundary Streaming Buffer for TTS

Implement a producer-consumer buffer that tokenizes LLM output streams into prosodic units (sentences) and triggers TTS synthesis as soon as a terminal punctuation mark is detected, rather than waiting for the full LLM response.

## Why
Current voice agents often wait for the full LLM response before initiating TTS, causing a noticeable delay. By streaming sentence fragments to the TTS engine, we overlap reasoning and synthesis, significantly reducing perceived latency and improving the naturalness of the agent's response.

## Implementation Steps
1.  **Buffer Logic:** Create a `SentenceBuffer` class in `workshop_bench/voice_utils.py` that accumulates tokens and yields complete sentences when punctuation is detected.
2.  **Threading:** Implement a `TTSWorker` thread that consumes the buffer and invokes the TTS API asynchronously.
3.  **Integration:** Update the main agent loop to push LLM tokens into the `SentenceBuffer` instead of waiting for the full completion.
4.  **Barge-in Hook:** Add a `clear()` method to the buffer to immediately stop synthesis if the VAD detects user speech.

## Risk
**Failure Mode:** The LLM might generate a long sentence without punctuation, causing the buffer to hang and delaying the start of audio.
**Mitigation:** Implement a "max-token-threshold" fallback: if the buffer exceeds 50 tokens without a punctuation mark, force-trigger synthesis for the current chunk.

## Self-Correction
I initially considered using regex for punctuation detection, but that fails on abbreviations (e.g., "Dr.", "Mr."). I will use a simple list of terminal punctuation characters and a look-ahead check to ensure the punctuation is followed by whitespace or end-of-stream to avoid false triggers.

**Confidence Score:** 9/10