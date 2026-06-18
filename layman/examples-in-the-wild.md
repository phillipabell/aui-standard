# AUI Systems You Can Use Today

The AUI standard is not a theoretical exercise. Multiple systems already meet -- or closely approach -- the six AUI criteria defined in the specification. This page describes the most notable ones as of early 2026.

---

## Claude Code (Anthropic)

A terminal-based AI agent for software development. You describe what you want in plain English. Claude Code reads your codebase, writes and edits files, runs shell commands, executes tests, manages git operations, and reports results.

It maintains persistent context across your session and can carry forward knowledge through memory files. It initiates when it has something to report -- test results, errors found, tasks completed. Before taking consequential actions like deleting files or pushing code, it asks for confirmation. You can interrupt at any time.

Claude Code meets all six AUI criteria. It is also one of the systems that inspired the standard.

---

## Cursor (Anysphere)

An AI-powered code editor built on VS Code. Cursor understands your entire project -- not just the file you have open, but related files, dependencies, and project structure. It suggests changes that span multiple files and can execute edits directly.

Cursor is strong on autonomous execution and transparent about the changes it proposes. It shows diffs before applying them and lets you accept or reject each change. Its persistent context within a session is excellent, though cross-session memory is more limited than some other AUI systems.

---

## Devin (Cognition)

An autonomous software engineering agent. Devin goes further than most AUI systems in autonomy: given a task, it plans an approach, writes code, sets up environments, runs tests, debugs failures, and iterates -- all with minimal human input.

Devin operates in its own sandboxed environment and provides a real-time view of what it is doing. You can watch it work, step in to redirect it, or let it run independently. It meets all six AUI criteria and pushes the boundary of how much autonomy users are comfortable delegating.

---

## GitHub Copilot Chat (GitHub / Microsoft)

An AI assistant integrated into VS Code and other editors. Copilot Chat understands your codebase context and can answer questions, explain code, suggest fixes, and generate new code.

It qualifies as a partial AUI. It handles natural language input well and can take some autonomous actions (generating code, explaining errors). However, it is more reactive than proactive -- it rarely initiates -- and its ability to execute multi-step plans independently is limited compared to full AUI systems. Think of it as a CUI that is evolving toward AUI.

---

## Gemini CLI (Google)

A terminal-based AI assistant with persistent context and tool use capabilities. Gemini CLI accepts natural language goals, can read and write files, execute commands, and maintain context across a session.

It is growing toward full AUI compliance. Its tool use and autonomous execution capabilities are solid and expanding. Cross-session memory and bidirectional initiative are areas where it continues to mature.

---

## Aider (aider-chat)

An open-source terminal AI for pair programming. Aider connects to various LLM backends and specializes in making code changes across your project. You describe what you want changed, and Aider edits the relevant files, creates commits, and shows you exactly what it modified.

Aider is strong on transparent agency -- it always shows the diff of what it changed -- and on human override. Its autonomous multi-step execution is growing as the project evolves. Being open-source, it is also a valuable reference for anyone studying how AUI systems are built in practice.

---

## What This List Tells Us

These systems vary in how fully they meet the AUI criteria. Some hit all six. Some are partial. That is expected -- the AUI paradigm is still young, and tools are converging on it from different directions.

What they share is the core pattern: an AI agent that acts, remembers, communicates transparently, and stays under human control. That pattern is the AUI.

These are just the first wave. As more tools adopt the AUI pattern, having a shared vocabulary helps us compare, evaluate, and improve them. The standard exists so that when someone says "this tool is an AUI," everyone knows exactly what that means.
