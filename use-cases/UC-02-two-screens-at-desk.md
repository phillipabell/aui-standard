# UC-02 — Two Screens at Desk

## Scenario

Phil is at his desk with a MacBook (built-in screen) and an external monitor. He asks the AUI to explain a code change. The MacBook has his terminal (Claude Code session) on it; the external monitor has a browser with the GitHub PR open.

## Sensory State

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | Yes (both screens) | Yes (both screens) | MacBook = terminal focus; external = browser |
| Audio   | Yes (mic)       | Yes (speakers)    | Available but not the primary interaction mode |
| Tactile | Yes (keyboard, mouse) | Yes (haptic)  | Full desk setup |

## Human State

Awake, at desk, coding. Inferred from: keyboard activity, terminal focus, time of day (working hours). Full sensory capacity available.

## The Interaction

**Output:** AUI produces a code explanation — a paragraph of text plus a code diff.

**Question:** Which screen does the output go to?

## Routing Decision

1. **Channel selection:** Visual (screen) — Phil is at desk in text-mode, this is conversational output in a coding context
2. **Device selection:** MacBook (terminal) — the AUI session is running in the terminal on the MacBook. Output belongs in the same context as the conversation
3. **No routing to external monitor** — the external screen has the PR the user is referencing. Putting the explanation *there* would obscure the context Phil is looking at
4. **Output isolation:** Single screen only. No audio narration — Phil is reading code, not listening
5. **Format:** Text block in the terminal — matches the interaction mode

**Key principle:** Output goes to the device running the AUI session, not the device displaying the referenced content. The user can glance between screens; the AUI should not rearrange their workspace.

## Preferences Applied

- `sensory.output.preferred_channel.conversational`: Visual (text) when at desk
- `sensory.isolation.allow_duplication.visual_audio`: false (don't narrate code explanations)
- Content type "conversational reply" → matches input channel (tactile/keyboard → visual/screen response, same device)
