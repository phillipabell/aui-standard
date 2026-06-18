# UC-06 — Sleeping — Queue for Morning

## Scenario

It's 2 AM. Phil is asleep. A job application confirmation email arrives — "Your application to Acme Corp has been received." The AUI is running on threepio (Mac Mini at home).

## Sensory State

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | No              | No                | Screens are dark/sleeping; Phil is not looking |
| Audio   | No              | No                | Speakers exist but audio at 2 AM is inappropriate |
| Tactile | No              | No                | No devices in contact with Phil |

## Human State

Asleep. Determined by: schedule preference (`sensory.human_state.schedule.sleep: "23:00-07:00"`), confirmed by absence of any input activity for several hours. All output channels are technically present (the computer exists) but none are appropriate.

## The Interaction

**Output:** AUI receives a job application confirmation. Priority: normal (not urgent — Phil doesn't need to act). Content: informational status update.

## Routing Decision

1. **All channels unavailable** — not because hardware is missing, but because the human state makes all output inappropriate
2. **Queue the notification** with metadata:
   - Priority: normal
   - Maximum age: 24 hours (after which, summarise into daily digest)
   - Category: job search / application status
3. **Do not:** Light up screens. Play sounds. Vibrate the phone. Send push notifications.
4. **Morning delivery:** When Phil's state transitions to "awake" (first input activity after 7 AM, or explicit "good morning"):
   - Deliver queued items in priority order
   - If multiple items queued overnight, summarise: "3 things came in overnight — one application confirmation, two emails. Want the details?"
5. **Exception handling:** If the notification were *urgent* (e.g., "interview in 2 hours at 4 AM" — unlikely but possible), the router would escalate to the highest-priority available channel despite sleep state. The escalation threshold is configurable.

## Preferences Applied

- `sensory.human_state.schedule.sleep`: "23:00-07:00" — all non-urgent output suppressed
- `sensory.degradation.fallback_order`: When all channels unavailable → queue
- Content type "background status" → never escalates past queue during sleep
- Morning delivery triggered by state transition (sleep → awake), not a fixed time
