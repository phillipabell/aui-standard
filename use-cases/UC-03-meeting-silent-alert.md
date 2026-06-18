# UC-03 — Meeting Silent Alert

## Scenario

Phil is in a work meeting (calendar-inferred, 10 AM–11 AM). An important alert arrives: a job application he submitted has been moved to "interview" status. His phone is face-down on the table; his laptop is open showing the video call.

## Sensory State

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | Yes (laptop screen) | Limited (must be subtle) | Laptop showing video call; phone face-down |
| Audio   | No              | No                | Meeting context — audio output would be disruptive |
| Tactile | Limited         | Yes (phone vibration) | Discreet typing possible; phone can vibrate |

## Human State

Awake, in a meeting, calendar-inferred. Social constraints: audio output is inappropriate, large visual notifications would be distracting and visible to colleagues on the video call. Only subtle, private channels are appropriate.

## The Interaction

**Output:** AUI needs to deliver the job status update. Not time-critical (Phil doesn't need to act immediately), but important enough that he'd want to know.

## Routing Decision

1. **Channel selection:** Tactile (phone vibration) — single short buzz, not repeated
2. **No audio** — meeting context makes audio output inappropriate
3. **No prominent visual** — a large notification on the laptop would be visible on the video call
4. **Queueing strategy:** Store the full notification for delivery after the meeting. The vibration is a "something is waiting" signal, not the content itself
5. **Post-meeting delivery:** When the calendar event ends (11 AM), the router detects state transition back to "at desk" and delivers the full notification: "Your Acme Corp application moved to interview stage — check your email for details"
6. **Priority classification:** Important but not urgent. If it were truly urgent (e.g., "interview in 30 minutes"), the router would escalate — perhaps a discreet on-screen notification despite the meeting

## Preferences Applied

- `sensory.human_state.schedule`: Meeting state from calendar (10–11 AM)
- `sensory.output.preferred_channel.alert`: Vibration-only during meetings
- `sensory.degradation.fallback_order.audio`: Visual (subtle) → tactile → queue
- Content type "background status" → peripheral delivery, full content deferred
