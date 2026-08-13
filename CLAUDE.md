# swe-skills

A collection of agent skills. One directory per skill under `skills/`.

## Every skill here is markdown only

**A skill is `SKILL.md` plus, at most, sibling markdown files and images. No
scripts — no `.sh`, no `.js`, no `.py`, nothing executable, no `scripts/`
directory.**

Commands and code the agent needs to run live *inside* the markdown, as fenced
blocks it copies out and executes: bash into a shell, JavaScript into the page.
That is the whole distribution format, so:

- A skill can be read start to finish before it is trusted. Nothing runs that the
  reader did not see.
- Installing is copying a directory. No `chmod`, no interpreter, no path
  resolution, nothing to keep in sync with where the skill happens to live.
- Do not "extract" a repeated command into a helper script. Repeat it in the
  markdown, or explain it once and reference it.
- Do not have the agent write a script to disk and run it. If the code is long,
  it still goes in the markdown as a block to paste.

If something genuinely cannot be expressed this way, that is a discussion to have
before writing it — not a `scripts/` directory to add quietly.

## Writing a skill

- `SKILL.md` carries YAML frontmatter with `name` and `description`. The
  `description` is what the agent matches against: say what the skill does *and*
  the phrases a user would actually type to trigger it.
- Keep `SKILL.md` to the procedure — numbered steps, in order, with the commands
  inline. Push detail (format cheat sheets, palettes, long tables) into sibling
  markdown the agent reads only when it needs it.
- Write the failure modes down. A "when it breaks" section listing the real error
  strings is worth more than more prose about the happy path.
- Say plainly when a step is destructive or irreversible, and what must be true
  before taking it.
- Each skill also gets a `README.md` for humans, and a row in the root README's
  table.

## Conventions

- Markdown wrapped at ~80 columns.
- Skills are self-contained: nothing outside its own directory, and no assumption
  about where it is installed (`~/.claude/skills/...` and friends are the user's
  business, not the skill's).
