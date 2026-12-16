# Universal setup prompt

A single prompt that anyone can paste into ChatGPT, Gemini, Claude, Copilot or another AI assistant. It turns the assistant into a personal one: it learns about the person, saves what it learns, and sets up useful jobs on a schedule.

**Easiest way to use it:** [open the website](https://claude.ai/artifact/LAHesHsb9VeH57579RGUkJ) and press the copy button.

**Who it is for.** Anyone, and especially people who are not technical: any email provider, phone or computer, with a job or without. It runs in five steps, and the person can stop after any of them.

**It fits the person.** The first question decides the route. For everyday life and getting organised, there are no files to look after: it uses the app's own memory and, where available, an always-on assistant such as dots in ChatGPT. For demanding work that builds up over weeks, it sets up files, project spaces and scheduled jobs.

1. **Quick start.** Six questions, about five minutes. Answer style comes as one default list to accept or change, and anything another AI already knows can be brought over.
2. **Connect** the apps the person already uses, whoever runs them, with the least access offered. It does not ask anyone to open a Gmail or Notion account unless nothing else works, and if nothing can connect it interviews the person instead and still sets up useful jobs.
3. **Learn.** The assistant reads a limited amount, shows what it found (people, projects, habits, open loops, things that do not add up), then asks about the gaps.
4. **Save, and lock the private things away.** Everyday route: the assistant saves to the app's own memory, including a short list of the people who matter. It shows what it knows, what it can look up and what it never sees, and helps put passwords and cards in the phone's own password manager and wallet. Project route: a short rules file and a separate context file, kept where the assistant can update them itself.
5. **Put it to work.** It suggests jobs from what the person does often: a morning summary, a travel helper, email drafts, a weekly review, home jobs and others. Each is offered as now, later or no, tested on real information, and only then scheduled.

**Safety.** Setup only reads. Scheduled jobs only read and report. The assistant may draft, but the person does all sending, booking and paying. The risk of instructions hidden in emails is explained in plain words.

**How it was built**
- Connection and schedule limits for Claude, ChatGPT and Gemini, and connections for Microsoft Copilot, were checked against their own help pages (December 2026).
- It is modelled on a personal setup in daily use, and revised after two real attempts in ChatGPT.
- Version 4.4 has not yet been run end to end on any platform.

**Files**
- [prompt.md](prompt.md): the prompt, ready to copy.
- [design-notes.md](design-notes.md): design choices, confidence, sources and known gaps.

**Known limits.** In December 2026, of the four checked, only ChatGPT was found to connect to iCloud Mail directly. What works depends on the app and plan: scheduled tasks need a paid plan on Claude and are limited on free ChatGPT. Menus change often, so the prompt tells the assistant to ask the person what they see.
