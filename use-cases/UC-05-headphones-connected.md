# UC-05 — Headphones Connected

## Scenario

Phil is at a coffee shop working on his laptop. He's been interacting via text (typing + screen). Midway through the session, he puts on his Bluetooth headphones.

## Sensory State

### Before Headphones

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | Yes (laptop screen) | Yes (laptop screen) | Primary interaction channel |
| Audio   | Yes (laptop mic) | No (inappropriate) | Mic works but speakers in public = privacy risk |
| Tactile | Yes (keyboard)  | Yes               | Full typing available |

### After Headphones

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | Yes (laptop screen) | Yes (laptop screen) | Still available |
| Audio   | Yes (headphone mic) | **Yes (private)** | Headphones create a private audio channel |
| Tactile | Yes (keyboard)  | Yes               | Still available |

## Human State

Awake, working at a public location (coffee shop — inferred from network/location or explicit). Before headphones: text-only was appropriate due to privacy. After headphones: private audio becomes available.

## The Interaction

**Channel gain event.** Bluetooth headphones connect during an active session. The sensory state map updates immediately.

**Output opportunity:** The AUI has a queued voice-suitable notification that was being held back because audio output was inappropriate in the public setting.

## Routing Decision

1. **Detection:** Router detects new Bluetooth audio device (headphones, not speakers)
2. **Classification:** Private audio output — headphones are personal, not shared like laptop speakers
3. **State map update:** Audio output channel changes from "unavailable (privacy)" to "available (private)"
4. **Immediate adaptation:** The router does not retroactively change anything already delivered. But:
   - Future conversational output can now include audio if appropriate
   - Queued audio-suitable content (the held notification) can be delivered
   - Sensitive content that was text-only can now optionally use audio
5. **Notification delivery:** "By the way — you got a message from your recruiter 10 minutes ago. Want me to read it?"
6. **No mode switch announcement** — the router adapts silently. It doesn't say "headphones detected, switching to audio mode." It just starts using the channel when appropriate.

## Preferences Applied

- `sensory.degradation.fallback_order`: Audio was unavailable → visual was used. Now audio is restored.
- `sensory.output.preferred_channel.sensitive`: "Screen only" when public, "audio OK" when headphones provide privacy
- Channel gain triggers re-evaluation of queued and future routing, not past routing
