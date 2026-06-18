# AUI vs Chatbots: What's the Difference?

The most common question about the AUI standard is: "Isn't this just a chatbot?" No. The difference is fundamental. A chatbot talks. An AUI acts.

Here is the comparison at a glance, followed by a closer look at each row.

---

## Side-by-Side

| Feature | Chatbot (CUI) | Agentic User Interface (AUI) |
|---------|---------------|------------------------------|
| Memory | Forgets between sessions | Remembers context across sessions |
| Initiative | Only responds when prompted | Can start conversations and surface issues |
| Actions | Gives advice and answers | Reads files, writes code, runs commands, manages systems |
| Multi-step work | One answer per question | Breaks goals into steps and executes them autonomously |
| Oversight | None needed -- it cannot do anything | Shows what it is doing, asks before risky actions |
| Interruption | Not applicable | You can stop, redirect, or take over at any time |

---

## Memory

A chatbot starts fresh every time. You open a new chat, and it has no idea who you are or what you discussed yesterday. Some chatbots offer "conversation history," but this is usually just a log you can scroll through -- the bot itself does not carry that context forward meaningfully.

An AUI remembers. It knows what project you were working on, what files you changed, what decisions you made, and what is still unfinished. When you say "pick up where we left off," it can.

**Example:** You tell a chatbot about a bug on Monday. On Tuesday, you have to explain the whole thing again. You tell an AUI about the same bug on Monday. On Tuesday, it says: "I see the fix I made yesterday -- want me to check if the deployment went through?"

---

## Initiative

A chatbot waits. It does nothing until you type something. Every interaction begins with you.

An AUI can initiate. It might notice that a background task finished, that an error appeared in your logs, or that a scheduled job needs attention. It brings these things to you proactively.

**Example:** A chatbot will never message you first. An AUI might say: "The test suite you asked me to run overnight completed. Four tests failed -- here are the details."

---

## Actions

This is the biggest difference. A chatbot can only talk. It generates text. If you ask it how to fix a bug, it describes the steps. You still have to open the file, make the edit, save it, and run the tests yourself.

An AUI can act. It reads your files, writes changes, executes commands, and interacts with real systems. It does the work, not just the talking.

**Example:** You tell a chatbot "fix the bug." It says: "Try changing line 42 from X to Y." You tell an AUI "fix the bug." It opens the file, changes line 42, runs the tests, and says: "Done. All tests pass."

---

## Multi-Step Work

A chatbot answers one question at a time. Each exchange is independent. If a task requires ten steps, you ask ten questions and do ten things.

An AUI decomposes a goal into steps and executes them as a sequence. You describe the outcome you want. The AI figures out the path and walks it.

**Example:** You say "set up a new API endpoint for user profiles." A chatbot gives you a list of instructions. An AUI creates the route file, writes the handler, adds the database query, updates the tests, and shows you the result.

---

## Oversight

A chatbot needs no oversight because it cannot do anything consequential. It only produces text. The worst it can do is give bad advice, which you then choose whether to follow.

An AUI can take real actions, so oversight matters. A well-designed AUI shows you what it is doing at each step. Before it does something significant -- deleting files, pushing code, modifying a database -- it asks for confirmation. You are always in the loop.

**Example:** An AUI finds a fix that requires deleting an old configuration file. Instead of just deleting it, the AUI says: "I need to remove config-legacy.yaml to apply this fix. It hasn't been used since January. OK to delete?"

---

## Interruption

With a chatbot, interruption is not really a concept. You type, it responds. There is no ongoing process to interrupt.

An AUI may be in the middle of a multi-step task when you decide to change direction. A good AUI handles this gracefully. You say "stop" and it stops. You say "actually, try a different approach" and it pivots. If your session drops unexpectedly, the AUI saves its state and resumes when you reconnect.

**Example:** The AUI is halfway through refactoring a module. You realize you want to handle the database layer first. You say "pause that -- let's do the database changes first." The AUI switches gears, remembering to come back to the refactoring later.

---

## The Bottom Line

A chatbot is a question-and-answer machine. An AUI is a working partner. The shift from CUI to AUI is not an incremental improvement -- it is a change in what the interface fundamentally does. Naming that change is the first step toward designing it well.
