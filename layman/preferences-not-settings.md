# Preferences, Not Settings

Every piece of software you use has a settings page. You open it, scroll through dozens of options, toggle some switches, pick a theme, close it, and forget about it until something annoys you enough to go back.

An Agentic User Interface should not work this way.

---

## The Settings Page Problem

A settings page is passive. It sits there, waiting for you to visit it. It doesn't know what time of day it is, whether you're at your desk or on your phone, or whether you've been frustrated with the font size for three weeks but never bothered to change it. It treats every preference as permanent until you manually update it. And it makes you do all the work.

This made sense when software was a tool that did exactly what you told it. But an AUI is an agent — it observes, learns, and acts. If it can read your code, run your tests, and manage your files autonomously, it should also be able to figure out that you prefer dark mode without making you hunt for the toggle.

## How AUI Preferences Work

Instead of a settings page, the AUI standard describes a preference model with three key differences:

**Preferences change over time.** An AUI gives more weight to recent choices than old ones. If you used light mode for a year but switched to dark mode last week, dark mode takes priority — but the AUI remembers you once preferred light mode. If you say "change it back," it knows what "back" means because it kept the history.

**Preferences depend on context.** You might want a concise, technical communication style during work hours and a more casual tone in the evening. You might prefer English on your laptop and Telugu on your phone. Rather than picking one setting that applies everywhere, the AUI learns which preferences fit which situations and applies them automatically.

**Preferences come from more than explicit commands.** Yes, you can tell the AUI "I prefer dark mode" and it will remember. But the AUI can also observe patterns: you switch to dark mode every evening. It can pick up on passive feedback: you sigh and say "ugghh" right after it changes a colour — that's probably a signal, even though you didn't explicitly say "I don't like this colour." The AUI should treat these signals carefully (it might ask "was it the colour that bothered you?") but it should notice them.

## "Change It Back"

One of the simplest and most powerful features in the AUI preference model is rollback. Every preference change is logged — what changed, when, why, and what the old value was. So when you say "change it back," the AUI can look at the log, find the most recent change, and reverse it. No settings page, no hunting for the right toggle. Just a natural-language undo.

This also means you can ask "why is this set to dark mode?" and the AUI can answer: "You said 'switch to dark mode' on Tuesday at 9 PM, and it's been that way since."

## Multi-Device, Multi-User

If you use an AUI across multiple devices — a laptop, a phone, a desktop at work — your preferences should travel with you where it makes sense. Language preference? Absolutely, that should follow you everywhere. Display resolution? No, that's specific to each screen. Font size? Maybe — it makes sense to share between similar devices but not between a phone and a 4K monitor.

The AUI standard classifies preferences into three categories: universal (travel everywhere), device-class (travel to similar devices), and hardware-bound (stay local). When a preference changes on one device, it gets proposed to the others — not forced. Each device evaluates whether the preference makes sense for its hardware and context before adopting it.

For multi-user scenarios — a family tablet, a shared terminal — the AUI maintains separate preference profiles and switches between them based on who's talking. Hardware settings (screen brightness, volume) stay fixed to whoever set up the session; personal preferences (language, tone) switch per turn.

## Your Data Belongs to You

The AUI standard recommends that preference data is user-owned. You should be able to export it, inspect it, and delete it. If you decide to switch to a different AUI system, your preferences should come with you. And if you want the AUI to forget everything it's learned about you, it should be able to do that completely.

This matters because preference profiles, if detailed enough, become identifying. Your language choices, time-of-day patterns, and interaction style add up to a behavioural fingerprint. The standard acknowledges this and recommends that implementors treat preference data with the same care as personal data.

## The Bottom Line

A settings page is a confession that the software doesn't understand you. An AUI should. Not perfectly, not immediately — but over time, through observation, inference, and conversation. The goal is not to eliminate user control. It's to make preference management a natural part of the interaction rather than a chore you avoid until frustration forces you into a menu.

The AUI learns what you like. You correct it when it's wrong. It remembers the correction. That's the model.

---

*This is a plain-English summary of the AUI standard's preference architecture (ADR-01, Sections 4.9, C04–C06). For the formal specification, see the [full standard](../dissertation/aui-standard.md).*
