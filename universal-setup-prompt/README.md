# Build your AI system

A single prompt that builds an AI system to suit your needs, inside the app you already use: ChatGPT, Claude, Gemini, Copilot or another. It asks which AI you use, or helps you choose one, then up to ten quick questions that depend on what you want help with. In about five minutes the AI knows what you need, has saved it, and has done one useful thing for you. It then offers to switch on an AI that works without being asked, where your app has one.

**Easiest way to use it:** [open the website](https://claude.ai/artifact/LAHesHsb9VeH57579RGUkJ) and press the copy button. Your AI walks you through every step, so there is nothing to learn first. The rest of this page is further information for anyone who wants it.

**Not using an AI yet?** The website has a chooser at the bottom: a dropdown for each app (ChatGPT, Claude, Gemini, Copilot, Muse, Grok and Instinct) with rough prices, what is good, what is less good, its agent and which email it reads.

**Who it is for.** Anyone, and especially people who are not technical: any email provider, phone or computer, whether they want help with a job, a business, study or running a home. They can stop after the questions, or after any extra.

**Quick setup (about five minutes).** Three questions are fixed: which AI, your name and country, and what you will use it for most. The AI then writes up to five more to fit your answers: what your days involve, what eats your time, who matters, which apps you use and what you already know. It ends with how you like answers, offered as one set to accept or change, and what is off limits. It saves the answers and does one useful thing straight away. Nothing has to be connected.

**Go further (optional).**
- First, an AI that works without being asked, often called an agent: a dot in ChatGPT, Claude Duet, or tasks in Gemini. The prompt connects email and calendar, checks the agent can see what was saved, sets it to ask before it acts, and gives it one standing job. Where there is no agent, it says which plan or which other app would give you one where you live.
- Then a menu, in any order, with anything that does not fit you left out:
  - Connect email and calendar, whoever runs them
  - Get to know you properly, from what you connected or a short interview
  - A job that runs on a schedule, such as a morning summary
  - Help with what you do most, from your answers
  - Passwords, cards and privacy
  - Bring over what another AI knows about you
  - One big project, with its own notes
  - Get better answers: how to ask, which mode to pick, photos, voice and research

**Safety.** Setup only reads. The AI may draft, but the person does all sending, booking and paying. Agents and scheduled jobs are set to ask before they send, change or delete anything, using the app's own setting, because a written rule is not real protection. The risk of instructions hidden in emails is explained in plain words.

**How it was built**
- Plans, prices, agents, connections and limits were checked against each company's own help and pricing pages where they could be read (17 to 19 December 2026). The sources are in the design notes.
- It was revised after two real attempts with early versions in ChatGPT and a live test of version 5 in Claude.
- Version 7 was tested in 24 simulated conversations: eight made-up users (among them a newcomer choosing an app, a retired home user, a Spanish-speaking student, someone in an incognito chat and someone who offers their login details), each run three times. Claude models stood in for each app, a second model played the user and a third graded every transcript against about 22 checks. It passed 93%.
- Version 7.1 fixes what that test found: an incognito chat now stops, a person with no agent where they live is pointed to an app that has one, and the menu no longer offers things that do not fit. The same 24 conversations were then run three more times. The results are in the design notes.
- Version 7.2 changes wording only: the prompt says "an AI system that suits my needs" and "an AI", not "assistant". The same 24 conversations were run once more and scored level with version 7.1.
- It has not yet been run in the real ChatGPT, Gemini or Copilot apps.

**Files**
- [prompt.md](prompt.md): the prompt, ready to copy.
- [design-notes.md](design-notes.md): design choices, confidence, sources and known gaps.

**Known limits**
- The prompt is about 4,400 words, because it carries notes on four apps.
- On weaker models it sometimes asks eleven questions, not ten, and can stay in English for a reply or two before switching to the person's language.
- Agents need a paid plan of about $20 a month. In December 2026, of the four main apps, only ChatGPT's was offered in the UK and EU.
- An AI asked which app to choose may favour its own maker. The prompt has it say who made it and recommend another app when that fits better.
- Prices are rough United States prices. The dollar figures for ChatGPT and Google come from press coverage, so the prompt has the AI look up the current price.
- On the website, the entries for Muse, Grok and Instinct rest on press reports and third-party guides. Grok's are the least certain.
- Only ChatGPT was found to connect to iCloud Mail directly. Menus change often, so the prompt tells the AI to ask the person what they see.
