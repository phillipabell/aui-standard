# UC-07 — Noisy Environment

## Scenario

Phil is at a busy coffee shop. Background noise is high — music, conversation, espresso machine. He's trying to interact with the AUI on his phone. No headphones.

## Sensory State

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | Yes (phone screen) | Yes (phone screen) | Small screen but usable |
| Audio   | Degraded (noisy mic) | No (public + noisy) | Mic captures ambient noise; speakers inappropriate |
| Tactile | Yes (touchscreen) | Yes (vibration)   | Phone touch input; haptic feedback available |

## Human State

Awake, in a public noisy environment. Inferred from: ambient noise level on microphone, location data (if available), or explicit statement. Audio input is unreliable; audio output is both a privacy risk and would be inaudible over ambient noise.

## The Interaction

**Input:** Phil wants to ask the AUI something. He could type on the phone keyboard or try speaking.

**Output:** AUI needs to deliver a response.

## Routing Decision

**Input handling:**
1. If Phil speaks: the router detects low signal-to-noise ratio on the microphone
2. Speech recognition confidence drops below threshold (e.g., < 0.7)
3. Router increases weight on tactile input — prompts Phil to type instead: displayed as a subtle suggestion, not a blocking error
4. If Phil continues speaking: the router does its best but flags low confidence to the AI agent, which may ask for confirmation on ambiguous words

**Output handling:**
1. **Visual (phone screen)** — primary output channel. Text on screen.
2. **No audio** — public space + noise = inappropriate and inaudible
3. **Tactile** — vibration for alerts/notifications only, not for content delivery
4. **Content adaptation:** Keep responses concise — small phone screen means long text is cumbersome. Prefer bullet points over paragraphs.

**Combined effect:** The interaction degrades gracefully to a text-on-phone experience — keyboard input, screen output — which is perfectly functional. The router doesn't force a mode that doesn't work (voice in noise); it adapts to what does work.

## Preferences Applied

- `sensory.output.preferred_channel.conversational`: Visual when audio unavailable
- `sensory.input.primary_modality`: Shifts from "any" to "tactile" when audio input degrades
- `sensory.isolation.allow_duplication`: N/A — only one output channel is viable
- Environmental inference: high ambient noise → audio input unreliable, audio output inappropriate
