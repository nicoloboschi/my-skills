# myskills

A collection of [agent skills](https://www.skills.sh) for software-engineering
work — the kind of thing you want your coding agent to be able to do, packaged so
Claude Code, Cursor, Codex, opencode and friends can pick them up.

## Skills

| skill | what it does |
|---|---|
| [nocrap](skills/nocrap) | A few plain-word lines on where things stand and what the agent needs from you. *"/nocrap"* |
| [lgtm](skills/lgtm) | Take a finished branch to merged: open the PR, review it, wait for green CI, merge. *"lgtm"* |

**Every skill here is markdown and nothing else** — no scripts, no executables.
The commands live in the skill's `SKILL.md` as fenced blocks the agent runs, so
you can read a skill end to end and know exactly what it will do.

## Install

Everything:

```bash
npx skills add nicoloboschi/myskills
```

Or one skill:

```bash
npx skills add nicoloboschi/myskills/lgtm
```

Or manually — clone anywhere and symlink the skills you want into your agent's
skills directory:

```bash
git clone https://github.com/nicoloboschi/myskills.git ~/dev/myskills
ln -s ~/dev/myskills/skills/lgtm ~/.claude/skills/lgtm
```

Each skill has its own README with requirements and usage — read that before
installing.

## Layout

```
skills/
  <skill-name>/
    SKILL.md        # the procedure the agent follows (name + description frontmatter)
    README.md       # human-facing docs: what it does, install, requirements
    reference.md    # optional: detail the agent loads on demand
    docs/           # optional: images used by the README
```

## Adding a skill

1. Create `skills/<name>/` with a `SKILL.md` carrying YAML frontmatter:

   ```yaml
   ---
   name: <name>
   description: What it does, and the phrases that should trigger it.
   ---
   ```

   The `description` is what the agent matches against, so write it for
   retrieval: say when to use the skill, in the words a user would actually type.

2. Keep `SKILL.md` to the procedure, with every command inline as a fenced block.
   Push detail (format cheat sheets, palettes, API tables) into sibling markdown
   the agent reads only when it needs it.

3. **Markdown only.** No `scripts/`, no `.sh`/`.js`/`.py`, nothing executable —
   see [CLAUDE.md](CLAUDE.md) for why, and for the rest of the house style.

4. Add a `README.md` for humans and a row to the table above.

5. Self-contained: a skill directory must work wherever it is installed, so never
   assume a path like `~/.claude/skills/...`.
