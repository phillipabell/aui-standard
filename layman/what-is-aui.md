# What Is an Agentic User Interface?

Every few decades, the way we talk to computers changes fundamentally. Each shift has made computers more accessible and more capable. The Agentic User Interface -- AUI -- is the latest shift, and it is happening right now.

---

## The Journey So Far

Think about how your relationship with computers has evolved.

**The command line (CLI)** was like writing precise instructions on a slip of paper and handing it to a machine. You had to know exactly what to say, in exactly the right format. Type `ls -la /home/user/docs` and the computer would list your files. Misspell one character and it would do nothing. The computer had zero initiative. It sat there until you told it what to do, and it did exactly that -- nothing more, nothing less.

**The graphical interface (GUI)** was like walking into a room where everything is labelled. Instead of memorizing commands, you could point at icons, click buttons, and drag files between folders. This is the world most people know: Windows, Mac, smartphones. It made computers usable by everyone, not just experts. But the computer was still passive. It waited for your click.

**The conversational interface (CUI)** introduced chatbots and voice assistants. Now you could talk to the computer in plain English. "What's the weather?" or "Set a timer for ten minutes." This was a genuine leap -- natural language instead of clicks or commands. But if you have ever used a customer service chatbot, you know the limits. It answers your question. It does not remember what you asked last week. It cannot go do something on your behalf. It just talks.

**The Agentic User Interface (AUI)** is what comes next. An AUI is not just a chatbot that gives better answers. It is an AI partner that can think ahead, remember what you worked on yesterday, take actions on your behalf, and tell you when something needs your attention.

The difference between a CUI and an AUI is the difference between texting a friend for advice and hiring a colleague who works alongside you.

---

## The Six Things That Make It an AUI

The standard defines six criteria that an interface must meet to qualify as an AUI. Here they are in plain language.

**1. You talk to it in normal language.**
You do not need to learn special commands or syntax. You say what you want in your own words. "The login page is broken" is a valid instruction. The AI figures out what that means and what to do about it.

**2. It remembers.**
When you come back the next day, it knows what you were working on. It knows what you tried, what worked, and what is still unfinished. You do not start from scratch every session.

**3. It can start conversations, not just respond.**
A chatbot waits for your message. An AUI might say: "The tests you asked me to run last night finished -- three passed, one failed. Here is the failing test." It brings things to your attention without being asked.

**4. It breaks goals into steps and executes them.**
You say "fix the bug." The AI reads the code, identifies the problem, writes a fix, runs the tests to make sure it works, and reports back. You gave it one goal; it carried out a dozen steps to achieve it.

**5. It shows you what it is doing.**
You are not left wondering what happened. The AI tells you what it is reading, what changes it plans to make, and why. Before it does something risky -- like deleting a file or pushing code to production -- it asks for your approval.

**6. You can always take the wheel.**
At any moment, you can interrupt, redirect, or stop the AI. You are never locked out. If you want to handle something yourself, you can. The AI is a partner, not a gatekeeper.

---

## A Concrete Example

Imagine you are a software developer working on a web application. The login page is broken -- users are getting an error when they try to sign in.

**With a chatbot (CUI):** You describe the error. The chatbot suggests some things you could try. You go do them manually, come back, describe what happened, get more suggestions, and repeat. The chatbot is helpful, but you are doing all the actual work.

**With an AUI (like Claude Code):** You say "the login page is broken -- users are getting an error on sign-in." The AI reads your project's code. It finds the file that handles authentication. It identifies a mismatched variable name introduced in a recent change. It writes a fix, runs your test suite to confirm the fix works, and reports: "Found a typo in auth.py line 42 -- `user_nme` should be `user_name`. Fixed it. All 87 tests pass." You review the change and approve it.

One sentence from you. A dozen steps from the AI. That is an AUI at work.

---

## Why Does This Need a Name?

New things need names so we can talk about them clearly. Right now, people call these systems "AI assistants" or "copilots" or just "AI tools." Those terms are vague. They could describe anything from a spellchecker to a fully autonomous agent.

AUI is a specific, testable category. It tells you exactly what to expect from the interface: persistent memory, shared initiative, autonomous execution, transparency, and human control. When a product says it is an AUI, you know what that means. When it does not meet the criteria, you can say so precisely.

As AI tools become a normal part of how people work, having a shared vocabulary matters. It lets developers build better tools, lets users set informed expectations, and lets the industry converge on good design practices instead of reinventing them in isolation.

The command line got a name. The graphical interface got a name. The chatbot got a name. Now the AI partner has one too.
