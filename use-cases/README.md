# AUI Sensory Routing — Use Cases

A living collection of concrete scenarios that illustrate sensory routing decisions.
Each use case shows the human's state, available channels, what needs to happen,
and the routing decision the sensory router makes.

Referenced from [D03 — Sensory Routing Architecture](../adm/phase-d/D03-sensory-routing-architecture.md).

---

## Index

| # | Title | Key Concept |
|---|-------|-------------|
| [UC-01](UC-01-driving-notification.md) | Driving Notification | Audio-only output, human state awareness |
| [UC-02](UC-02-two-screens-at-desk.md) | Two Screens at Desk | Multi-device visual routing |
| [UC-03](UC-03-meeting-silent-alert.md) | Meeting Silent Alert | Calendar-inferred state, privacy constraints |
| [UC-04](UC-04-voice-plus-pointing.md) | Voice Plus Pointing | Input fusion (speech + visual gesture) |
| [UC-05](UC-05-headphones-connected.md) | Headphones Connected | Channel gain, mid-session adaptation |
| [UC-06](UC-06-sleeping-queue.md) | Sleeping — Queue for Morning | All channels unavailable, graceful queueing |
| [UC-07](UC-07-noisy-environment.md) | Noisy Environment | Degraded input, privacy-aware output |
| [UC-08](UC-08-multimodal-reply.md) | Multimodal Reply | Content-aware channel splitting |

---

## Use Case Format

Each use case follows this structure:

```markdown
# UC-XX — [Title]

## Scenario
[1-2 sentences describing the situation]

## Sensory State
| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | ...             | ...               | ...   |
| Audio   | ...             | ...               | ...   |
| Tactile | ...             | ...               | ...   |

## Human State
[Awake/asleep, location, activity, inferred or explicit]

## The Interaction
[What needs to happen — input, output, or both]

## Routing Decision
[What the sensory router decides, and why]

## Preferences Applied
[Which user preferences influenced the decision]
```

---

## Contributing

New use cases should be numbered sequentially and added to the index above.
Focus on scenarios that test edge cases or novel combinations of the
sensory routing principles from D03.
