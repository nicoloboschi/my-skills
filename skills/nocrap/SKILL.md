---
name: nocrap
description: Give a short, plain-words status of the current work — the problem, what you are trying, results so far, what you need from the user, and any blocker. No code names, no jargon. Use when the user says "nocrap", "/nocrap", "where are we", "give me the short version", "tldr", or "status in plain words".
---

# nocrap — where we are, in plain words

Stop and write a status of the work so far. One or two short lines per item,
in this order:

- **Problem:** what is wrong or missing, and why it matters.
- **Trying:** what you are doing about it.
- **Results:** what works now, what does not, what you found out.
- **Need from you:** the decision or input you want, with just enough context
  to decide — the options and what each one means. "Nothing" if nothing.
- **Blocker:** what stops progress right now. "None" if none.

Rules:

- Simple words a non-engineer could follow.
- No function, file, class, variable or command names. No code. Describe what
  things *do*, not what they are called.
- High level only. No step-by-step history, no details nobody asked for.
- Be honest: if something failed or you are unsure, say so plainly.
