# lgtm

An [agent skill](https://www.skills.sh) that takes a finished branch all the way
to merged. Say **"lgtm"** and the agent does the whole tail end of the change:

1. **Opens a PR** if there isn't one — branching off the default branch first if
   your commits landed there, committing what's still in the working tree, pushing,
   and filling in the repo's PR template.
2. **Reviews the diff** using *your repo's* review standard: a review command or
   skill the repo ships, else the checklists in `CLAUDE.md` / `AGENTS.md` /
   `CONTRIBUTING.md`, else the host's built-in review. Findings get fixed and
   pushed before the merge, not filed after it.
3. **Waits for CI**, polling until the checks settle, failing fast on the first
   red one.
4. **Merges** with a method the repo actually allows, deletes the branch, and
   syncs you back to the default branch.

## Install

```bash
npx skills add nicoloboschi/swe-skills/lgtm
```

Or symlink it — see the [repo README](../../README.md).

## Requirements

The [GitHub CLI](https://cli.github.com), authenticated:

```bash
gh auth login
```

That's it. Everything else is `git` and the repo you're standing in.

## Usage

> lgtm

> ship it

> open a PR and merge it when CI is green

## What it will not do

The merge is the irreversible step, so the gates before it are real. The agent
stops and asks — rather than merging — when:

- the PR isn't yours,
- the review found something that should block,
- CI is red for reasons unrelated to the change,
- a human requested changes, or the repo requires an approval it can't give
  itself (it will offer `gh pr merge --auto` instead),
- the diff contains something you clearly didn't mean to ship.

## What's in it

Markdown, only — the skill is a procedure plus the `gh` commands it runs, all
visible in [`SKILL.md`](SKILL.md). Nothing is installed and nothing executes that
you can't read first: `gh pr create`, `gh pr checks --watch`, `gh pr merge`, and
the judgement about when *not* to run them.

## Gotchas this handles for you

- **`gh pr checks` right after a push** reports "no checks" and exits non-zero,
  because the workflows haven't registered yet — indistinguishable from a repo
  with no CI. The skill waits and re-checks before drawing either conclusion.
- **Green CI is not "mergeable".** The base can move underneath a PR, so the state
  is re-read immediately before merging: `CONFLICTING`, `BEHIND` and `BLOCKED` are
  each handled differently instead of being retried into a mess.
- **Squash isn't always allowed.** The merge method comes from the repo's own
  settings rather than a hardcoded flag.
- **Reviewing only your last edit** misses what the PR actually says. The review
  step reads the full `base...HEAD` diff.
