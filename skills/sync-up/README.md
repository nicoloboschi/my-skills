# sync-up

An [agent skill](https://www.skills.sh) that gets your worktree ready for new
work. Say **"/sync-up"** and the agent:

- fetches the remote and finds its main branch (`main`, `develop`, ...)
- stashes any local changes and tells you what they were
- checks if those changes are already merged — if so it drops them (and tells
  you), otherwise it keeps the stash
- switches to a new random branch (`wip/1201-a3f9`) off the latest main

Your old branch is left alone.

## Install

```bash
npx skills add nicoloboschi/my-skills/sync-up
```

Or symlink it — see the [repo README](../../README.md).
