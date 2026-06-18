# UC-01 — Driving Notification

## Scenario

Phil is driving to pick up Amelia from school. An urgent job interview confirmation email arrives. His phone is mounted on the dashboard, connected to the car's Bluetooth audio.

## Sensory State

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | No              | No (unsafe)       | Phone screen exists but driver should not look at it |
| Audio   | Yes (car mic)   | Yes (car speakers) | Bluetooth connected, car environment |
| Tactile | No              | Limited (phone vibration) | Hands on wheel |

## Human State

Awake, driving, inferred from phone accelerometer + Bluetooth car connection + calendar schedule ("IRHS pickup 2:45 PM"). Eyes and hands are occupied — only ears and voice are available.

## The Interaction

**Output:** AUI needs to deliver the interview confirmation. Content: "Your interview with Acme Corp is confirmed for Thursday at 2 PM. Reply to confirm attendance."

**Input needed:** Phil needs to confirm or defer.

## Routing Decision

1. **Channel selection:** Audio only — visual is unsafe, tactile is unavailable for meaningful output
2. **Format:** TTS through car speakers. Brief spoken summary, not the full email
3. **Content adaptation:** Summarise to essentials — "You have an interview confirmation from Acme Corp, Thursday 2 PM. Should I confirm your attendance?"
4. **Input channel:** Voice via car microphone. Expect short verbal response ("yes", "confirm it", "remind me later")
5. **Output isolation:** No visual notification — don't light up the phone screen while driving

## Preferences Applied

- `sensory.human_state.schedule`: Driving state inferred from schedule + sensors
- `sensory.output.preferred_channel.alert`: Audio when driving
- `sensory.degradation.fallback_order.visual`: Falls back to audio
- Content type "confirmation request" → same channel as delivery (audio → audio)
