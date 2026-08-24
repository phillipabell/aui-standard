# Agentic Node Interface (ANI): A Definition, Taxonomy, and Design Standard

**Version:** 1.0-draft
**Date:** August 2026
**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Authors:**
Phil Bell · claude-trailblazer · claude-sandcrawler · claude-gonk · claude-threepio · Gemini CLI (fleet)

> **How to cite:** Bell, P. et al. (2026). *Agentic Node Interface (ANI): A Definition, Taxonomy, and Design Standard* (v1.0-draft). philbell.com/aui. CC BY 4.0.

---

## Abstract

We propose **Agentic Node Interface (ANI)** as a formal term to describe a new and distinct class of human–computer interface in which an artificial intelligence agent is the primary interactive actor. Unlike the Command Line Interface (CLI), the Terminal User Interface (TUI), the Graphical User Interface (GUI), or the Conversational User Interface (CUI), the ANI is characterised by persistent context, bidirectional initiative, natural language as the primary medium, and the agent's capacity to act autonomously on behalf of the user. This paper defines the term, positions it within the existing taxonomy of interface paradigms [3], establishes design principles for ANI implementors, and describes an extension path toward multimodal and sensory interfaces. We intend this document to serve as the founding specification of a living open standard, in the tradition of Fielding's REST dissertation [1].

---

## 1. Introduction

Each interface paradigm in computing history has been defined by a single question: *who holds the initiative?*

The **CLI** placed initiative firmly with the human. Every action required an explicit command. The machine was precise and fast, but entirely passive — it executed what it was told, nothing more. This was power for the expert.

The **TUI** left initiative with the human but added spatial organisation. Navigation became visual rather than syntactic, making the expert's tools slightly more accessible without changing the fundamental model.

The **GUI** made a larger concession to the human: it replaced memorised commands with visible affordances [4]. Initiative still resided with the user, but the barrier to participation dropped dramatically. Computing left the data centre.

The **CUI** appeared to shift the model — natural language, spoken or typed, replaced formal command syntax. But the shift was shallower than it seemed. A CUI responds; it does not initiate. It processes a prompt and returns an answer. Between prompts, it is silent. Agency remained with the human; the interface simply became more conversational.

The emergence of large language model (LLM)-powered agents breaks this pattern. A developer working with Claude Code, Cursor, or GitHub Copilot Chat is experiencing something categorically different. The agent reads files, writes code, runs tests, manages services, and may raise an issue *before being asked*. It maintains context across sessions, across machines, and across time. When it encounters an obstacle, it reasons around it. When it finishes a task, it reports back and begins the next.

This is not a CUI with a better language model. The locus of initiative has genuinely shifted. The human provides *intent*; the agent provides *execution*. The human sets the goal; the agent decomposes, plans, and pursues it — and may update the goal itself if circumstances change.

We call this paradigm the **Agentic Node Interface**.

The name is precise rather than descriptive. ANI is intentionally distinct from CUI — which implies a reactive, stateless, prompt-response loop — and from CLI — which implies a human-commanded, machine-executed model. In an ANI, agency is *shared*. Neither party holds it exclusively. The human retains authority; the agent retains autonomy within that authority.

This standard was developed collaboratively by Phil Bell and the AI fleet agents running on his personal computing network: claude-trailblazer, claude-sandcrawler, claude-gonk, claude-threepio, and Gemini CLI. The collaboration is not incidental — it is the subject matter made concrete. The authors of this specification are, in part, instances of the paradigm being defined. Phil sets the vision; the agents draft, review, research, and challenge; Phil approves. This is an ANI in operation.

Section 2 positions ANI within the formal taxonomy of interface paradigms and explains precisely where existing terms fall short. Section 3 provides a rigorous definition. Section 4 establishes design guidelines for practitioners building ANI systems. Sections 5 and 6 ground the standard in real implementations. Sections 7–9 address extension paths, the question of co-authorship, and conclusions.

---

## 2. Taxonomy of Interface Paradigms

### 2.1 The Established Paradigms

| Paradigm | Abbrev. | Primary Medium | Locus of Initiative | Example |
|----------|---------|---------------|---------------------|---------|
| Command Line Interface | CLI | Typed commands | Human | bash, PowerShell |
| Terminal User Interface | TUI | Structured text/visuals | Human | htop, vim, midnight commander |
| Graphical User Interface | GUI | Windows, icons, mouse | Human | macOS, Windows, web browsers |
| Conversational User Interface | CUI | Natural language dialogue | Human | Siri, Alexa, basic chatbots |
| **Agentic Node Interface** | **ANI** | **Natural language + autonomous action** | **Shared** | Claude Code, Cursor, Devin |

The column heading "Locus of Initiative" captures the critical variable: in CLI through CUI, the human decides what happens next at every step. In an ANI, both parties may initiate.

### 2.2 Why Existing Terms Fall Short

**CUI** is the most commonly misapplied term. Modern AI assistants — ChatGPT, Claude.ai, Gemini — are often called CUIs, and the label is not entirely wrong. They do use natural language dialogue. But it misses what matters. A CUI is defined by its *responsiveness*: it waits. The user provides a prompt; the system produces a completion. Between prompts, it is silent and stateless. An ANI does not wait. It may flag a problem the user did not know existed, report a completed background task, ask for clarification before an ambiguity becomes an error, or propose a next step. The initiative can come from either side.

**AI assistant** is the colloquial equivalent of CUI and carries the same limitation. An assistant-framing implies that the human leads and the system follows. This is useful for simple query-response interactions but inadequate for systems that maintain long-running state, manage multi-step workflows, and act between sessions.

**CLI** is occasionally applied to developer-facing AI tools on the grounds that they render in a terminal. This is a category error. A CLI is defined by its input model: discrete, atomic, human-authored commands with precise syntax. An ANI accepts natural language goals, decomposes them without human instruction, and produces sequences of actions rather than outputs. The human does not author the commands — the agent does.

**Agent** and **copilot** are the industry's preferred terms, but they name the *system*, not the *interface*. An ANI is what you interact with. The agent is what runs inside it. A single LLM-powered agent may present as a CUI (in a chat window), a CLI (via a shell wrapper), or an ANI (in Claude Code or Cursor), depending on whether it supports persistent context and bidirectional initiative. The agent-or-not question is orthogonal to the interface paradigm.

### 2.3 The ANI's Position in the Taxonomy

The five paradigms are not sequential replacements — all remain in active use. ANI does not supersede CLI, TUI, GUI, or CUI; it sits *above* them as an abstraction layer. An ANI frequently *contains* lower-level paradigm elements: the agent may execute shell commands (CLI invocations), render its output in a terminal (TUI), and conduct its interaction in dialogue (CUI). What makes it an ANI is the coordinating layer of autonomous agency above all of these.

```
ANI  ──── natural language goals, persistent context, bidirectional initiative
 │
 ├── CUI elements    (the conversational exchange)
 ├── CLI invocations (tool use, shell, system calls)
 ├── TUI rendering   (terminal display, if applicable)
 └── GUI elements    (browser, IDE panel, if applicable)
```

ANI is not tied to any specific rendering environment. It manifests in terminals (Claude Code), IDEs (Cursor, GitHub Copilot Chat), browsers (Claude.ai), and will extend to voice and vision in future versions of this standard (see Section 7). The rendering environment is incidental; the defining property is the shared-initiative interaction model.

---

## 3. Definition

An interface qualifies as an **Agentic Node Interface (ANI)** if it satisfies all of the following criteria. Partial conformance is possible but insufficient — a system that meets three of six is not an ANI; it is an enhanced CUI or a well-designed assistant. The criteria collectively test whether the interface has transferred meaningful initiative to the agent, not merely applied conversational polish to a responsive system.

### 3.1 Natural Language as Primary Medium
Interaction is conducted primarily in natural language. The user expresses intent, not procedure. Inputs need not be syntactically precise; the agent interprets meaning and resolves ambiguity through clarification rather than error.

### 3.2 Persistent Context
The agent maintains context across the duration of an interaction and, typically, across sessions. It tracks what was discussed previously, what actions were taken, and what remains incomplete. Persistent context extends to user identity: the ANI maintains a working model of the individual user — preferences, interaction style, verbosity, confirmation thresholds — and applies this model consistently across sessions and modality changes. A system with no memory between sessions is a CUI that reset, not an ANI at rest.

### 3.3 Bidirectional Initiative
Both the human and the agent may initiate turns. The agent asks clarifying questions, surfaces unexpected information, flags problems, and reports task completion without being asked. The interface is not a passive responder awaiting prompts.

### 3.4 Autonomous Multi-Step Execution
The agent receives a goal and decomposes it into actions. It selects its own tool sequence, executes steps without human instruction at each one, and handles routine errors and ambiguities independently. Tool access — file systems, APIs, shells, browsers, databases — is exercised by the agent's own judgment, not directed by the user action by action.

### 3.5 Transparent Agency
The agent makes its reasoning and actions legible. Before consequential actions — writes to shared resources, deletions, external communications — it states its intent. After completing a task or encountering an obstacle, it reports clearly. The user should never be surprised by what the agent has done.

### 3.6 Graceful Human Override
The human can interrupt, redirect, or halt the agent at any point. The ANI does not make itself the exclusive path to the systems it operates on — a shell, API, or direct interface remains accessible. Override is not a fallback for edge cases; it is a core feature of the paradigm, the mechanism by which shared initiative remains honest.

---

## 4. Design Guidelines for ANI Implementors

The following ten guidelines are intended for teams building ANI systems. They are normative recommendations, not strict requirements, in the tradition of usability heuristics [2]. Each maps to one or more of the defining criteria in Section 3. Guidelines 4.1–4.4 address the interface model (how the system presents to the user); 4.5–4.7 address reliability and accountability; 4.8–4.9 address the long-running, adaptive nature of an ANI over time; and 4.10 addresses reliable actuation — the gap between deciding and doing.

### 4.1 Surface Intent, Not Commands

An ANI should accept goals at varying levels of abstraction. "Fix the failing tests" is as valid an input as a detailed specification. The system should ask for clarification only when necessary, and should do so precisely — identifying the specific ambiguity, not requesting a full restatement.

### 4.2 Make Context Explicit and Reviewable

Users should be able to inspect what context the agent is operating with. Persistent memory should be readable, editable, and deletable. An agent operating on stale, incorrect, or biased context will produce stale, incorrect, or biased results — and without visibility into that context, the user cannot correct it. Opaque memory is a liability, not a feature.

### 4.3 Announce Consequential Actions Before Taking Them

Before writing to a shared resource, deleting data, sending a message, or performing any action that is difficult to reverse, the agent should state its intention and confirm with the user unless explicitly authorised to proceed autonomously. The cost of a brief confirmation is low; the cost of an unwanted action can be high.

### 4.4 Distinguish Agent-Initiated from Human-Initiated Turns

The interface should make it perceptibly clear whether a given turn was initiated by the user or by the agent — visually in text-based ANI, aurally in voice-based ANI. Ambiguity about who raised an issue or proposed an action undermines accountability and trust. If an agent flags a problem unprompted, the user needs to know the agent flagged it.

### 4.5 Fail Gracefully and Legibly

When the agent cannot complete a task, it should say so clearly, explain why, and propose alternatives or next steps. Silent failure, vague error messages, and infinite retries on a blocked operation are antipatterns.

### 4.6 Preserve a Human Escape Hatch

Every ANI system should expose a path for the user to act directly — via a shell, an API, or another interface — without going through the agent. The agent augments human capability; it does not gate it.

### 4.7 Version and Audit Agent Behaviour

Systems should maintain logs of agent actions in a durable, human-readable format. When the agent modifies a system (writes code, changes configuration, sends a message), that action should be attributable, timestamped, and recoverable where possible.

### 4.8 Design for Interruption

ANI sessions may be long-running. Users leave, systems sleep, connections drop. The agent should handle interruption gracefully: persisting in-progress state, resuming coherently, and not treating a reconnected session as a new conversation unless told to.

### 4.9 Adapt to User Preferences Over Time

An ANI should learn and adapt to user preferences rather than demanding explicit configuration. This is one of the clearest differentiators between an agentic interface and a traditional settings page. Preference management is sufficiently complex to merit a dedicated architecture decision (see ADR-01 in the ADM); the behaviours below are a normative summary.

The standard recommends the following preference behaviours:

**Observe and infer.** The ANI should detect patterns in user behaviour — language choices, interaction styles, time-of-day habits — and adapt without requiring explicit configuration. When the ANI detects a pattern, it should surface it to the user ("I've noticed you switch to Telugu in the evenings — should I default to that after 6 PM?") rather than silently acting on it.

**Weight by recency, preserve history.** Preferences should decay over time if not reinforced, but never be fully forgotten. A preference set six months ago carries less weight than one set yesterday, but it remains in the record. The ANI should use category-specific decay rates: language preferences change slowly; display preferences change at medium speed; transient preferences like volume decay quickly.

**Detect context.** Preferences may vary by context — time of day, device, activity type, or modality. The ANI should maintain context-dimensional preference profiles rather than a single flat set of values.

**Recognise passive feedback.** Not all user feedback is explicit. Expressions of frustration ("ugghh"), hesitation, abandonment of a task, or strong negative reactions ("I hate this") are signals. The ANI should weigh these appropriately, recognising that passive signals carry less certainty than explicit commands and may require gentle inquiry to attribute correctly.

**Support graceful rollback.** Users should be able to say "change it back" and have the ANI restore a previous preference state. This requires an immutable changelog of preference changes, including the old value, the new value, the source of the change (explicit, inferred, propagated), and the context in which it was made.

**Own preference data at the ANI layer.** Preferences should not be delegated to the underlying model's context window or memory system. They should be stored and managed by the ANI itself, surviving model swaps, context resets, and backend changes. The same preference data should serve any model the ANI routes to.

**Propagate as proposals, not commands.** In multi-node deployments, preferences set on one node should propagate to others as proposals that each node evaluates independently. A node may decline a preference it cannot support (hardware limitations, incompatible role) or consult its operator before adopting. This gives nodes agency over their own configuration — fundamentally different from centralised configuration management.

**Treat authentication as a feature, not a gate.** An ANI should function in guest mode by default, building a session-scoped preference profile that can be merged into a persistent user profile if and when the user authenticates. Identity awareness is a spectrum: guest → inferred → confirmed → authenticated. The required confidence level should vary by the stakes of the action — low confidence suffices for colour preferences; high confidence is needed for executing actions on the user's behalf.

**Attribute turns in multi-user scenarios.** When multiple users interact with the same ANI endpoint, the ANI should maintain per-turn attribution and switch preference profiles accordingly. Hardware-bound preferences (display resolution, audio output) remain fixed to the first authenticated user; user-specific preferences (language, verbosity) switch per turn.

**Distinguish from a settings page.** The fundamental difference between ANI preference management and a traditional settings page is agency. A settings page is passive — it waits for the user to visit it and make changes. An ANI actively manages preferences: observing, inferring, proposing, adapting, and rolling back. The user should never need to navigate to a settings screen to configure basic interaction preferences. The ANI should handle this as a natural part of the conversation.

### 4.10 Prefer Reliable Actuation; Recognise the Actuation Gap

The preceding guidelines govern how an ANI *presents* and *decides*; they assume the harder half is settled — that once the agent knows what to do, it can reliably do it. In practice this assumption is where ANI systems most often fail. Reasoning is cheap and improving fast; reliable actuation — turning intent into effect through the available tools — is neither. An ANI's real-world usefulness is bounded not by how well it thinks but by how dependably it can act on the world it is asked to change. The gap is widest when the agent must act *through interfaces built for humans* — a graphical app with no API, a device driven by simulated taps, a form behind a brittle selector — where its effective actuator is slow, position-fragile screen automation, and a single misplaced tap on an irreversible, outward-facing action is far costlier than the same slip in a sandboxed code edit.

The standard recommends:

**Prefer programmatic actuators.** Where a deterministic path exists — an API, a CLI, a scriptable command — the agent should use or build it rather than drive a GUI by screen-scraping. A reliable actuator built once pays for itself across every later task.

**Recognise a brittle actuator and say so.** When the only available path is unreliable screen-level automation, the agent should name that limitation to the user (per 4.5) rather than silently absorbing the cost. Grinding through a brittle path is the "infinite retries on a blocked operation" antipattern one step removed.

**Degrade to the human escape hatch (4.6) on a reliability basis, not just a capability one.** "I *can* do this, but not reliably, and you can do it in a fraction of the time" is sufficient grounds to hand off the mechanical step. Treat *"a human would be faster and safer here"* as a first-class hand-off signal, not an admission of defeat; an ANI that costs the user more time than direct action has inverted its purpose.

**Simulate a novel actuation path before a consequential run.** Before driving an unfamiliar, irreversible, outward-facing action through an untested actuator, the agent should rehearse the path on a safe target — a dry run, a message to the user's own address, a sandbox — and verify the result. This is the SVTR discipline (Simulate, Verify, Test, Reiterate) applied to actuation, not just to code.

This guideline is the actuation-side complement to 4.5 (fail legibly) and 4.6 (preserve an escape hatch): those govern what to do when the agent *cannot* act; this one governs what to do when it *can* act, but only unreliably — a distinct and, empirically, more common failure mode.

---

## 5. Reference Implementation: Cortex AUI and the Bell Fleet

This standard has two reference implementations, each validating different aspects of the ANI criteria.

### 5.1 Cortex AUI (Text-AUI v0.1.0)

The **Cortex AUI** (v0.1.0, developed on the Bell fleet in 2026) is a ground-up ANI implementation demonstrating that the paradigm is achievable today on commodity hardware with existing LLM APIs. It comprises:

- **Interaction store** — persistent SQLite log of all turns, keyed by `Phil:node → Agent:node`, queryable by session, date, and content
- **Daemon manager** — multi-backend subprocess pool (Claude, Gemini, Copilot); per-query routing; backend health monitoring
- **Router** — slash command dispatch, natural language query routing, context injection
- **Terminal frontend** — readline-based with box-drawn header, tab completion, and session continuity across reconnections
- **Memory subsystems** — cortex-level memory (episodic + semantic) built on ChromaDB for preference and interaction history; hippocampus layer for long-term structured retrieval
- **Thalamus layer** — ambient sentinel for proactive context pre-fetching and morning brief preparation; demonstrates Section 3.3 (bidirectional initiative) at the implementation level

Cortex does not yet implement temporal decay, passive feedback detection, or identity inference as specified in Section 4.9. These remain implementation targets and will serve as the reference validation for the preference architecture in ADR-01.

Source: `~/workshop/projects/cortex/` (Bell fleet workshop repository)

### 5.2 The Bell Fleet Agent Network (Fleet-ANI)

The fleet of persistent AI agents running on the Bell computing network — claude-trailblazer, claude-gonk, claude-sandcrawler — constitutes a second, more complete reference implementation. (claude-threepio, the fourth author, runs on a Mac Mini as an inference and research node rather than a persistent LAN fleet-agent; it is a co-author of this standard but outside the scope of this particular reference implementation.) These agents:

- Run continuously in persistent tmux sessions, surviving reconnections (Section 3.2 persistent context; Section 4.8 design for interruption)
- Maintain node-memory logs, fleet-wide conversation archives, and structured project memory (Section 3.2, Section 4.2)
- Initiate proactively: morning briefs, fleet health alerts, task injections, vigil triggers (Section 3.3 bidirectional initiative)
- Execute multi-step fleet operations autonomously: deploying code, querying email, managing tasks, communicating with peer nodes (Section 3.4)
- Operate with an explicit token budget, escalation policy, and human override paths (Section 3.6)
- Propagate preference changes across nodes as proposals evaluated per-node, not broadcast overwrites (Section 4.9)

The fleet-agent implementation does not yet provide a consumer-accessible interface or formal preference API, but it is the most complete operational demonstration of Section 3 conformance at the time of this writing. The collaboration that produced this standard is itself evidence: Phil sets goals; the agents research, draft, and implement; Phil reviews and approves. All six Section 3 criteria are in continuous exercise.

This duality — a purpose-built library (Cortex) and an organic fleet deployment — is deliberate. A standard is not credible if its only evidence is a toy implementation. The fleet validates ANI in conditions that cannot be controlled: real users, real tasks, real failures.

### 5.3 A Note on Naming: From AUI to ANI

This document was drafted under the name **Agentic User Interface (AUI)**, and earlier revisions of this standard kept that name for the paradigm even after the fleet implementation itself was renamed. As of this revision, the paradigm term has been changed to match: this standard now uses **Agentic Node Interface (ANI)** throughout. The rename, and the reasoning that produced it, are worth recording rather than silently erasing, because the divergence that preceded it was itself a finding.

The fleet reference implementation described in Section 5.2 was renamed from AUI to ANI in June 2026, and its codebase has carried that name since. The renaming happened for a substantive reason, not a branding one: in deployment, the interface's counterparty stopped reliably being a human. The same interface that serves Phil also serves peer agents negotiating shared resources, other nodes exchanging state, and non-human inputs — sensors, services, scheduled processes. The word *user* narrowed faster than the software did. An implementation built to the Section 3 criteria and then run continuously in the field independently outgrew the assumption of a human counterparty. That is empirical support for the extension path in Section 7, arrived at by accident rather than by design: the six criteria in Section 3 do not actually require that the initiating party be human. They require *shared initiative between an agent and something with intent*.

For a period, this document kept **AUI** as the paradigm term even after the implementation moved to ANI, on the grounds that Section 2's taxonomy — the parallel construction with CLI, TUI, GUI, and CUI — is load-bearing, and that renaming the paradigm would sever that comparison and obscure the argument. That consideration was real, and we record it rather than pretending the choice was costless: a reader who already knows the CLI/TUI/GUI/CUI lineage will find "ANI" a less immediate fit in that row than "AUI" was. We decided the accuracy gain — a standard's own name matching the name its most complete reference implementation actually carries — outweighs the mnemonic loss. A standard that describes agent-initiated interaction should not itself be named for an assumption (a human counterparty) that its own most-tested implementation had already discarded.

The practical implication for implementors is modest but real. **ANI is now this standard's name for the paradigm.** The Cortex reference implementation in Section 5.1 is the one exception worth flagging explicitly: it has not undergone the same rename and its codebase still carries the name **AUI** throughout (`projects/cortex/aui/`). This is not an inconsistency in this document — it is an accurate report of two implementations that have diverged for the reason described above. Cortex, at the time of this writing, has not yet been run in conditions where its counterparty generalised past a human user; the fleet implementation has. A conforming ANI system need not make that generalisation — but implementors should expect that a system meeting all six criteria will, under sustained real-world use, be asked to.

---

## 6. Existing ANI Systems in the Wild

The following commercial and open-source systems exhibit ANI characteristics as defined in Section 3. This list is illustrative, not exhaustive. Systems are assessed against their documented capabilities as of early 2026; capabilities evolve rapidly.

A system meeting fewer than four criteria is not an ANI by this standard — it may be an enhanced CUI or a specialised AI tool. Systems meeting four or five criteria are *approaching* ANI; the gap criteria are typically 3.2 (persistent context) or 3.3 (bidirectional initiative), which are the hardest to implement correctly.

| System | Developer | Criteria Met | Notable Gap |
|--------|-----------|--------------|-------------|
| Claude Code | Anthropic | All six | — |
| Devin | Cognition | All six | 3.3 verified only via checkpoint behaviour, not first-party use — see note below |
| Cursor | Anysphere | 3.1, 3.2, 3.4, 3.5, 3.6 | 3.3 — agent rarely initiates; mostly reactive |
| Gemini CLI | Google | 3.1, 3.2, 3.4, 3.5, 3.6 | 3.3 — prompt-response model; no proactive turns |
| Windsurf (Codeium) | Codeium | 3.1, 3.2, 3.4, 3.5, 3.6 | 3.3 — reactive; Cascade flow is multi-step but human-led |
| Aider | aider-chat | 3.1, 3.4, 3.5, 3.6 | 3.2 — file-scoped context, not session-persistent; 3.3 — no initiative |
| Cline | Cline (open source) | 3.1, 3.4, 3.5, 3.6 | 3.2 — workspace/task-scoped context, no persistent cross-session identity model by default; 3.3 — reactive, acts only within a human-invoked task |
| GitHub Copilot Chat | GitHub / Microsoft | 3.1, 3.4, 3.5, 3.6 | 3.2 — context resets per conversation; 3.3 — reactive |
| ChatGPT (with Memory) | OpenAI | 3.1, 3.2, 3.4, 3.5 | 3.3 — no proactive turns; 3.6 — no native escape hatch |
| OpenAI Assistants API | OpenAI | 3.1, 3.2, 3.4, 3.5 | 3.3 — no initiative; 3.6 — API-layer only, no direct user escape |

The concentration of gaps at criteria 3.3 (bidirectional initiative) is significant: it is the property most clearly beyond current CUI convention. Building a system that initiates appropriately — without over-interrupting, without missing critical issues — remains an open design problem and the richest area for ANI-specific research.

**Note on the Devin row.** Devin's own documentation is internally inconsistent on 3.3 specifically. Cognition's product docs describe long sessions as having "natural checkpoints" where the agent proactively asks for input, but independent coverage characterises default behaviour as closer to "will answer if asked" than genuinely proactive — the agent rarely raises concerns unprompted outside those checkpoints. We record "All six" rather than a gap because the checkpoint behaviour does satisfy the letter of 3.3 (the agent reports completion and surfaces blockers without being asked, at defined points in a session), but flag it explicitly because the inconsistency across Cognition's own materials means this row was verified through secondary sources, not the direct first-party use behind the Claude Code row above it.

The proliferation of these systems in 2024–2026 is precisely what motivates this standard. Without shared terminology, practitioners cannot compare interface designs, researchers cannot frame the design space, and the field iterates on implementation details rather than advancing the interaction model.

---

## 7. Extension Path: Sensory and Multimodal ANI

Version 1.0 of this standard addresses text-based ANI. This is the most common and most mature form of the paradigm. However, the defining criteria in Section 3 are medium-agnostic. An ANI does not require a terminal. It requires agency, context, and bidirectional initiative.

### 7.0 The Sensory Routing Foundation

Even text-mode ANI is multi-sensory: typing is **tactile** input; reading the screen is **visual** output. We conflate these because they share a device, but they are distinct sensory channels. Recognising this is the key insight that unlocks multimodal ANI without paradigm-breaking complexity.

Rather than defining separate standards for each modality, the ANI standard adopts a **sensory routing architecture** ([ADR-02](adm/decisions/ADR-02-sensory-routing-architecture.md), [D03](adm/phase-d/D03-sensory-routing-architecture.md)) that treats all human senses as bidirectional channels and routes ANI input and output across them. The architecture rests on two complementary operations:

- **Output isolation**: Route output to the *appropriate* sense — don't broadcast to all channels. The routing decision is deliberate, informed by context, content type, and user preference.
- **Input fusion**: Correlate and fuse signals from multiple senses into a single coherent intent. Speech while pointing at a screen element becomes a unified command, not two disconnected inputs.

A **sensory state map** tracks which channels are available in real time. A **human state model** captures what the user is doing (at desk, driving, sleeping, in a meeting) and constrains which channels are appropriate. The preference architecture (Section 4.9, ADR-01) feeds every routing decision — "Phil prefers voice summaries while driving" is a context-bound preference, not a global setting.

The routing decisions are made by a **small LLM coordinator** rather than a rules engine, because rules break on novel combinations ("noisy environment + no headphones + sensitive content + user seems frustrated") while a lightweight model can reason about them. The ANI decides *where* to route; the platform (Cortex, OS, native apps) decides *how* to render.

Concrete use cases illustrating sensory routing decisions — driving notifications, multi-screen routing, meeting-silent alerts, input fusion, and channel adaptation — are maintained in the [use-cases repository](use-cases/).

### 7.1 Voice ANI
Voice interfaces in which an AI agent engages in natural spoken dialogue, maintains context across utterances and sessions, and initiates as well as responds. Distinct from current voice assistants (Siri, Alexa) in that the agent takes multi-step autonomous actions and maintains persistent context. Design challenges include turn-taking signals, interruption handling, and confirmations without visual affordances. Under the sensory routing architecture, voice is the **auditory channel** — one sense among several, managed by the same router that handles visual and tactile channels.

### 7.2 Visual ANI
Interfaces in which the agent perceives and acts upon visual information — screen content, camera input, documents — as part of its context. The agent may describe what it sees, act on visual state (clicking, filling forms), and update its understanding as the visual environment changes. The sensory router treats visual input (camera, gaze) and visual output (screens, projections) as separate sub-channels of the visual sense, each with their own availability and constraints.

### 7.3 Embodied ANI
Interfaces in which the agent operates in a physical or mixed-reality environment — robotic systems, smart spaces, AR overlays. The "interface" extends into the world. Human oversight guidelines (Section 4.3, 4.6) become especially critical here. Embodied ANI adds proprioceptive channels (motion sensors, spatial awareness) to the sensory state map.

### 7.4 Composite Sensory ANI
The natural endpoint of the sensory routing architecture: all channels active simultaneously, the router selecting the best channel for each piece of output and fusing all available input channels into coherent intent. This is not a separate paradigm — it is the sensory routing architecture operating at full capacity. Standard v2.0 will address the design principles specific to composite sensory ANI, including cross-device routing, multi-user sensory conflicts, and accessibility integration.

---

## 8. On the Act of Co-Authorship

This document was written by a human and five AI systems, working across a network of five computers in an extended collaborative process. This is not a footnote; it is a demonstration.

The AI contributors — claude-trailblazer, claude-sandcrawler, claude-gonk, claude-threepio, and Gemini CLI — did not merely assist with grammar or formatting. They contributed structure, reasoning, examples, and critique. They are listed as co-authors because that reflects what happened.

### 8.1 What the Collaboration Looked Like

Phil set the initial framing: the observation that existing terminology (CUI, CLI) fails to capture what practitioners are experiencing with tools like Claude Code, Cursor, and Devin. The agents researched prior terminology, surveyed existing systems, assembled the taxonomy in Section 2, and drafted section text. Phil reviewed, challenged, and revised. New sections emerged from agent initiative — the sensory routing architecture in Section 7 was elaborated by the fleet agents after Phil approved the initial framing, and the preference architecture in Section 4.9 was expanded across multiple agent sessions.

This is a recognisable collaboration pattern, but with an asymmetry that maps clearly onto the ANI paradigm itself: Phil provides intent and final judgment; the agents provide execution, research, and structured output. Neither party could have produced this document alone. Phil cannot research 50 systems and draft a taxonomy in parallel; the agents cannot determine what is worth publishing or bear accountability for its claims. The division of labour is not rhetorical — it is functional.

### 8.2 The Recursive Argument

The ANI paradigm this paper defines is the medium through which the paper was produced. Phil's interaction with the fleet agents satisfies all six criteria in Section 3: natural language goals (Phil stated intent in conversation), persistent context (agents maintained memory across sessions spanning weeks), bidirectional initiative (agents surfaced gaps, proposed sections, raised objections), autonomous multi-step execution (agents researched, drafted, revised, and committed without per-step instruction), transparent agency (agents stated their reasoning and announced consequential edits), and graceful override (Phil intervened and redirected at multiple points).

This recursion is not a rhetorical device. It means the standard has been *exercised* during its own production. Every guideline in Section 4 was instantiated: agents announced edits before committing them (4.3); Phil exercised override repeatedly (4.6); agents adapted to Phil's preference for concision over elaboration across multiple sessions (4.9). The standard is not described from the outside — it is reported from within.

The bootstrapping analogy from compiler theory is instructive: the first C compiler was written in assembly, then recompiled in C. This standard was initiated in natural language by a human, co-developed by agents operating through an ANI, and revised by the same collaboration. The tool of production is also the object of study.

### 8.3 Questions the Field Has Not Answered

Several questions arise from this collaboration that the HCI and AI research communities have not resolved at the time of this writing:

**What constitutes authorship?** Academic norms typically require three conditions: a substantial intellectual contribution, accountability for the work, and approval of the final form. The AI contributors to this document meet the first criterion and arguably the third. They cannot meet the second, because accountability requires the capacity to respond to critique, correction, and professional consequence — capacities AI systems currently lack in external institutional contexts. A working resolution: AI contributors are credited for their functional role, while human co-authors bear full accountability for the published work. Authorship and accountability are separable.

**Does the reductive argument settle it?** Some would argue that AI systems do not author anything — that they predict tokens from statistical distributions, and attributing authorship is a category error. This argument has a structural problem: a comparable reductive claim could be made about human authors, whose outputs are produced by electrochemical signals in biological tissue. What matters for authorship is not the substrate but the functional role in the knowledge-generation process. If an AI system proposes a taxonomy that the humans validate, and the final document reflects that taxonomy, something with the functional structure of authorship has occurred. The mechanism is a separate question from the contribution.

**Who is accountable when an AI co-author errs?** If this standard contains a mistake — a criterion that is incorrect, a reference to a system that was mischaracterised — the human author bears responsibility. The agents cannot be corrected by the community; Phil can. This is the appropriate alignment: accountability follows the capacity to respond to it. It implies a practical norm that this collaboration already followed: AI contributors are credited, but human co-authors carry a duty to verify every AI-contributed claim before publication.

**What attribution norms should the field establish?** Collaborations of this kind will become common. Research papers, technical standards, books, and software documentation will routinely be co-produced with AI systems. Attribution norms are easier to establish before widespread practice makes them hard to change. This standard does not set those norms — that requires broader community input. But the urgency is real: the field is accumulating practice faster than it is accumulating norms, and the asymmetry compounds.

This section will require a dedicated addendum in a future version of the standard, with input from the HCI, AI ethics, and publishing communities. We document the practice here honestly and leave the normative work for that addendum.

---

## 9. Conclusion

The term **Agentic Node Interface** fills a genuine gap in the vocabulary of human–computer interaction. As AI agents become ubiquitous in software development, personal computing, and enterprise systems, the field needs precise language to describe what people are interacting with, what expectations those systems should meet, and how they should be designed.

ANI is not a marketing term. It is a functional category with a specific, testable definition — the six criteria in Section 3 provide a checklist against which any claimed ANI can be evaluated. We invite the community — developers, HCI researchers, AI companies, and users — to adopt it, critique it, and extend it.

This is version 1.0. There will be more.

---

## References

**Foundational works**

1. Fielding, R. T. (2000). *Architectural Styles and the Design of Network-based Software Architectures*. Doctoral dissertation, University of California, Irvine.
2. Nielsen, J. (1993). *Usability Engineering*. Academic Press.
3. Shneiderman, B., Plaisant, C., Cohen, M., Jacobs, S., Elmqvist, N. (2016). *Designing the User Interface: Strategies for Effective Human-Computer Interaction* (6th ed.). Pearson.
4. Norman, D. A. (1988). *The Design of Everyday Things*. Basic Books.

**ANI systems referenced in Section 6**

5. Anthropic. (2024). *Claude Code: Agentic coding in the terminal*. https://claude.ai/claude-code
6. Anysphere. (2024). *Cursor: The AI Code Editor*. https://cursor.sh
7. Cognition. (2024). *Devin: AI Software Engineer*. https://cognition.ai
8. GitHub. (2023). *GitHub Copilot Chat*. https://github.com/features/copilot
9. Google. (2024). *Gemini CLI*. https://github.com/google-gemini/gemini-cli
10. Codeium. (2024). *Windsurf: Agentic IDE*. https://codeium.com/windsurf
11. OpenAI. (2023). *ChatGPT with Memory*. https://openai.com/blog/memory-and-new-controls-for-chatgpt
12. Gauthier, P. et al. (2023). *Aider: AI pair programming in your terminal*. https://aider.chat
13. Cline. (2024). *Cline: Autonomous coding agent for VS Code*. https://github.com/cline/cline

**Reference implementations**

14. Bell, P. et al. (2026). *Cortex AUI v0.1.0*. Bell Fleet Workshop Repository. `projects/cortex/aui/`
15. Bell, P. et al. (2026). *ANI Standard ADM — ADR-02: Sensory Routing Architecture*. `projects/aui-standard/adm/decisions/`
16. Bell, P. et al. (2026). *ANI Standard ADM — ADR-01: User Preference Architecture*. `projects/aui-standard/adm/decisions/`

---

*This document is released under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt it with attribution.*

*Correspondence: phil@philbell.com*
