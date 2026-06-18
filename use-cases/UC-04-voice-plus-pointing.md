# UC-04 — Voice Plus Pointing

## Scenario

Phil is at his desk reviewing a long document on screen. He points at a specific paragraph and says "summarise this." The AUI has access to both the microphone (speech) and the screen content (visual context).

## Sensory State

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | Yes (screen content, cursor/gaze position) | Yes (screen) | Document visible; cursor position trackable |
| Audio   | Yes (microphone) | Yes (speakers)    | Phil is speaking; environment is quiet |
| Tactile | Yes (mouse pointing) | Yes              | Mouse used for pointing gesture |

## Human State

Awake, at desk, reading/reviewing. Active engagement with document content. Multi-modal input: voice + pointing gesture occurring simultaneously.

## The Interaction

**Input fusion scenario.** Two signals arrive within 1 second:
1. **Auditory input:** Speech — "summarise this"
2. **Tactile/visual input:** Mouse cursor positioned over paragraph 3 of the document

Neither signal is complete alone:
- "Summarise this" — what is "this"?
- Cursor over paragraph 3 — what action?

## Routing Decision

**Input fusion:**
1. Router detects two signals within the 2-second correlation window
2. Small LLM coordinator evaluates: speech contains a deictic reference ("this") that requires a visual referent. Cursor position provides the referent.
3. Fused intent: "Summarise paragraph 3 of the current document"
4. Confidence: high (0.95) — deictic + pointing is a well-understood multi-modal pattern
5. Forwarded to AI agent as unified intent with source attribution

**Output routing:**
1. The summary is conversational output in response to a voice command
2. Content type: short summary — suitable for either audio or visual
3. Decision: **Audio** (TTS) — Phil initiated with voice, so the reply should match the input channel. Natural conversational flow: he spoke, the AUI speaks back.
4. The summary is also brief enough for audio delivery (under 30 seconds)
5. If the summary were long or contained structured data, the router would switch to visual

## Preferences Applied

- Input fusion: 2-second correlation window (default)
- Content type "conversational reply" → matches input channel (audio → audio)
- `sensory.output.preferred_channel.summary`: Audio when initiated by voice
- `sensory.isolation.allow_duplication.audio_visual`: false — speak OR display, not both
