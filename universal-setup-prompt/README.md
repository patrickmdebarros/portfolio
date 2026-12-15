# Universal setup prompt

A single prompt that anyone can paste into ChatGPT, Gemini, Claude, Copilot or another AI assistant. It interviews them, then writes their personal standing instructions: the notes the assistant reads before every conversation.

**Who it is for.** People who are not technical. The core is ten questions, mostly yes or no or multiple choice, and takes about ten minutes. Memory, connected apps, actions and agent tools are optional extras, offered only if the person asks for them and only if their tool supports them.

**What it covers that people tend not to think of**
- Answer length, a summary at the end of long answers, and formatting for reading on a phone.
- Honesty set up as tasks ("give the strongest objection before agreeing"), because a plain "don't flatter me" works less well.
- Research standards: original sources over marketing and affiliate content, a warning that AI citations are often wrong, dates on anything that changes.
- Privacy basics: what never to type into a chat, and where the setting that stops chats being used for training lives.
- For those who connect email or files: the least access that does the job, and the hidden-instructions risk explained in plain words.

**How it was built**
- Each platform's settings locations and limits were checked against that platform's own help pages (December 2026).
- The writing rules come from published evidence on what makes instructions work: fewer instructions are followed better, emphasis words backfire on current models, and reasons help.
- An outside audit was run against the prompt, and twelve of its points were applied.
- Now being tested with non-technical users; it has not yet been run end to end on every platform.

**Files**
- [prompt.md](prompt.md): the prompt, ready to copy.
- [design-notes.md](design-notes.md): design choices, confidence by platform, sources and known gaps.

**Known limits.** Settings menus change often; the prompt tells the assistant to say when it is not sure and to ask the person what they see. Several platforms' instruction locations are rated medium confidence or below in the design notes.
