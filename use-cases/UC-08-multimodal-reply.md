# UC-08 — Multimodal Reply

## Scenario

Phil is at his desk with headphones on, working on a code review. He asks the AUI: "What changed in the last commit?" The AUI's response has two parts: a short verbal summary and a long code diff.

## Sensory State

| Channel | Input Available? | Output Available? | Notes |
|---------|-----------------|-------------------|-------|
| Visual  | Yes (screen)    | Yes (screen)      | Full desktop, terminal visible |
| Audio   | Yes (headphone mic) | Yes (headphones, private) | Private audio available |
| Tactile | Yes (keyboard, mouse) | Yes             | Full desk setup |

## Human State

Awake, at desk, coding with headphones on. Full sensory capacity. Private audio channel available (headphones). Currently doing a code review — visual attention is on code.

## The Interaction

**Output:** The AUI produces a response with two distinct content types:
1. **Summary:** "Three files changed — the auth middleware was refactored, a new test was added, and the config schema was updated." (~15 seconds of speech)
2. **Code diff:** 87 lines of unified diff across three files.

These are different content types with different optimal channels.

## Routing Decision

**Content-aware channel splitting:**

1. **Summary → Audio (headphones):** The summary is short, conversational, and initiated by a voice-compatible interaction (Phil typed, but headphones are available and the content is summary-length). Spoken delivery lets Phil hear the overview while his eyes stay on the screen.

2. **Diff → Visual (terminal):** Code diffs are inherently visual — line numbers, +/- markers, syntax highlighting. Audio delivery of a diff would be unusable. The diff is rendered in the terminal where Phil can scroll, review, and reference it.

3. **Sequencing:** Audio summary first (3 seconds), then visual diff appears. The summary primes Phil's attention — he knows what to look for in the diff before it appears.

4. **Output isolation applied:** The summary is NOT also displayed as text (unless Phil has `sensory.isolation.allow_duplication.audio_visual = true`). The diff is NOT narrated. Each piece of content goes to its optimal channel only.

**Key principle:** A single AUI response can be split across multiple sensory channels based on content type. The router doesn't treat "the response" as an atomic unit — it analyses the content and routes each component independently.

## Preferences Applied

- `sensory.output.preferred_channel.summary`: Audio when headphones available
- `sensory.output.preferred_channel.code`: Visual always (code is inherently visual)
- `sensory.isolation.allow_duplication.audio_visual`: false (don't duplicate across channels)
- Content type analysis: router identifies two distinct content types within one response and routes each independently
