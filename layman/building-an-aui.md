# Building an AUI: A Simplified Guide

The AUI standard includes nine design guidelines for teams building agentic interfaces. The full specification uses precise language aimed at researchers and standards bodies. This document translates those guidelines into practical advice for developers.

Think of these as the nine things you need to get right if you want your AI-powered tool to be a genuine AUI and not just a chatbot with extra features.

---

## 1. Accept Goals, Not Commands

Let users say what they want, not how to do it.

A command-line tool requires exact syntax: `git rebase -i HEAD~3`. An AUI should accept: "Clean up the last three commits." The user describes the outcome. The AI figures out the procedure.

This does not mean you ignore precise instructions when users give them. Some users want to say "rebase the last three commits interactively" and that is fine. The point is that imprecise, goal-level language should also work. If the AI needs more information, it should ask a specific question -- not reject the input.

**Practical advice:** Design your intent parser to handle a range of specificity. "Fix the tests" and "fix the assertion error in test_auth.py line 47" should both be valid starting points.

---

## 2. Show Your Context

Users should be able to see what the AI remembers and what it is working with.

Persistent memory is one of the defining features of an AUI. But if users cannot inspect that memory, they cannot trust it. Opaque context leads to mysterious behavior: the AI makes a decision based on something it remembers from three days ago, and the user has no idea why.

Make memory readable. Make it editable. Let users delete things the AI has remembered. If the AI is carrying forward context from a previous session, show that context at the start of the new session or make it easily accessible.

**Practical advice:** Provide a command or view that shows the AI's current context -- what files it has read, what it remembers from prior sessions, what assumptions it is operating on.

---

## 3. Ask Before Doing Risky Things

Before the AI takes a consequential action, it should confirm with the user.

This is about trust. An AUI that deletes files without asking, pushes code without confirmation, or sends messages on your behalf without approval will quickly lose the user's confidence. The cost of a two-second confirmation prompt is negligible. The cost of an unwanted destructive action can be enormous.

Define what counts as "consequential" for your system. Deleting data, writing to shared resources, sending communications, modifying production systems -- these all qualify. Reading files and running tests generally do not.

**Practical advice:** Create a clear policy for which actions require confirmation and which can proceed automatically. Let power users configure this threshold. Default to cautious.

---

## 4. Make It Clear Who Is Talking

Distinguish AI-initiated messages from human-initiated messages.

In a long AUI session, the conversation can get complex. The AI might initiate a message to report something. The user might give a new instruction. Another AI-initiated message might ask a clarifying question. If these all look the same, the conversation becomes confusing and hard to review later.

Use visual cues, labels, or formatting to make it immediately obvious whether a given message came from the user or from the AI. This is especially important in multi-user or multi-agent scenarios.

**Practical advice:** At minimum, prefix or visually distinguish agent turns from human turns. If your system supports multiple agents, identify which agent is speaking.

---

## 5. Fail Clearly

When something goes wrong, say so plainly.

Silent failure is the worst outcome. The AI tries something, it does not work, and it either says nothing or produces a vague message like "an error occurred." The user is left guessing.

A good AUI explains what it tried, what went wrong, and what the options are. "I tried to run the test suite but the database connection timed out. This usually means the database server is not running. Want me to check its status, or would you prefer to handle it?"

**Practical advice:** Every error path should produce a human-readable explanation. Include what was attempted, what failed, and at least one suggested next step. Never swallow errors silently.

---

## 6. Keep an Escape Hatch

Users should always be able to do things directly, without going through the AI.

An AUI augments human capability. It does not replace the user's ability to act. If the AI is confused, stuck, or just not what the user wants for a particular task, there must be a way to step around it and work directly -- via a shell, an API, a file editor, or whatever the underlying system exposes.

This also means the AI should not monopolize system access. It should not lock files, hold exclusive connections, or make itself the only path to the resources it manages.

**Practical advice:** Design your AUI so the user can always drop into a direct interface. If your tool wraps a shell, make sure the raw shell is still accessible. If it manages files, make sure the user can still open them in their own editor.

---

## 7. Keep Logs

Record what the AI did so it can be reviewed later.

When an AI agent modifies code, changes configuration, sends messages, or takes any consequential action, that action should be logged. The log should be human-readable, timestamped, and attributable -- you should be able to tell that the AI made a specific change at a specific time.

This serves multiple purposes: debugging when something goes wrong, auditing for compliance, understanding what happened during an unattended session, and building trust with users who want to verify the AI's work.

**Practical advice:** Log every tool invocation, every file write, every external API call. Use a structured, append-only format. Make logs easily searchable. Consider integrating with version control so that AI-authored changes are attributable in the commit history.

---

## 8. Handle Interruptions

AUI sessions get interrupted. Design for it.

Users walk away from their computers. Network connections drop. Laptops go to sleep. Systems restart. A robust AUI handles all of this gracefully.

When a session is interrupted, the AI should persist its in-progress state. When the session resumes, it should pick up where it left off -- or at least report what was happening when the interruption occurred. It should not treat a reconnected session as a brand-new conversation unless explicitly told to start fresh.

**Practical advice:** Save session state periodically, not just at the end. When resuming, summarize what was in progress. If a multi-step task was interrupted mid-way, offer to continue from the last completed step.

---

## 9. Learn Preferences, Don't Demand Configuration

Do not build a settings page and call it done.

An AUI is an agent. It observes, it learns, it adapts. If it can autonomously read files, run tests, and manage services, it should also be able to figure out that the user prefers dark mode in the evening without making them navigate to a settings screen.

This does not mean ignoring explicit preferences. If a user says "I prefer concise responses," honour that immediately. But also watch for patterns: if the user consistently edits your verbose output down to bullet points, that's a signal. If they switch languages at the same time every day, that's a habit worth learning.

Keep a history of preference changes. When the user says "change it back," you should know what "back" means because you logged every change, the old value, the new value, and when it happened. Rollback should be a natural-language operation, not a menu dive.

Be careful with passive feedback. If the user says "ugghh" right after you change something, that is probably negative feedback — but you don't know which change caused it if you changed three things. Ask gently rather than guessing: "I changed the colour scheme, the font, and the verbosity. Which one bothered you?"

If your AUI runs on multiple devices, think about which preferences should travel and which should stay local. Language and tone follow the user everywhere. Font size might follow between similar devices. Screen resolution stays on the device it belongs to. When a preference changes on one device, propose it to others rather than forcing it.

Most importantly: own the preference data at the AUI layer, not inside the model's memory. If you store preferences in the LLM's context window, they disappear on context reset, model swap, or long conversations. Preferences should be a first-class data store that any model backend can query.

**Practical advice:** Build a preference store separate from your model's context. Log every change. Support "change it back" from day one. Start with explicit preferences, add inference later. Classify preferences by portability (universal, device-class, hardware-bound) so multi-device sync makes sense.

---

## Putting It All Together

These nine guidelines are not a checklist to satisfy once and forget. They are design principles that shape every interaction in your system. A well-built AUI feels like working with a competent, transparent, respectful colleague. A poorly-built one feels like fighting with an opaque, unpredictable tool.

The guidelines are deliberately practical. They do not require exotic technology or novel research. They require thoughtfulness about what users need from an AI that can actually do things, not just talk about them.

Build the tool you would want to work with. Then check it against these nine points.
