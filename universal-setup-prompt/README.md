# Universal setup prompt

A single prompt that anyone can paste into ChatGPT, Gemini, Claude, Copilot or another AI assistant. Ten quick questions turn it into a personal assistant in about five minutes. A menu then offers more, for anyone who wants it.

**Easiest way to use it:** [open the website](https://claude.ai/artifact/LAHesHsb9VeH57579RGUkJ) and press the copy button.

**Who it is for.** Anyone, and especially people who are not technical: any email provider, phone or computer, with a job or without. They can stop after the ten questions, or after any extra.

**Quick setup (about five minutes).** Ten questions, most answered with one letter: what to call you, what fills your days, what would help most, how long and in what tone to answer, when to disagree, when to decide for you, what you already know, the people in your life, and what is off limits. The assistant saves the answers and does one useful thing straight away. Nothing has to be connected.

**Go further (optional, in any order).**
- Connect email and calendar, whoever runs them
- Get to know you properly, from what you connected or a short interview
- A job that runs by itself, such as a morning summary
- Your people and their birthdays
- Passwords, cards and privacy
- Bring over what another AI knows about you
- A travel helper
- One big project, with its own notes

**Safety.** Setup only reads. Scheduled jobs only read and report. The assistant may draft, but the person does all sending, booking and paying. The risk of instructions hidden in emails is explained in plain words.

**How it was built**
- Connection and schedule limits for Claude, ChatGPT and Gemini, and connections for Microsoft Copilot, were checked against their own help pages (December 2026).
- It is modelled on a personal setup in daily use, and revised after two real attempts with earlier versions in ChatGPT.
- Version 5 has not yet been run end to end on any platform.

**Files**
- [prompt.md](prompt.md): the prompt, ready to copy.
- [design-notes.md](design-notes.md): design choices, confidence, sources and known gaps.

**Known limits.** In December 2026, of the four checked, only ChatGPT was found to connect to iCloud Mail directly. What works depends on the app and plan: scheduled tasks need a paid plan on Claude and are limited on free ChatGPT. Menus change often, so the prompt tells the assistant to ask the person what they see.
