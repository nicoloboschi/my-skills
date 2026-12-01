---
name: sync-up
description: Get the current worktree ready for new work — fetch the remote's main branch (main, develop, whatever it is), stash any local changes, tell the user what they were and whether they are already merged (drop them if so), then switch to a fresh randomly-named branch off the latest main. Use when the user says "sync-up", "/sync-up", "sync up", "fresh branch", "start clean from main", or "get me on latest main".
---

# sync-up — fresh branch off the latest main

Run every block from the worktree's root. Stop at the first failure and tell the
user what broke — never stash or switch on top of a failed step.

## 1. Check the worktree is in a sane state

```bash
git rev-parse --show-toplevel && git branch --show-current
git status | grep -Ei 'rebase|merging|cherry-pick|revert|bisect' || echo "no operation in progress"
```

If a rebase, merge, cherry-pick, revert or bisect is in progress: **stop** and
ask the user. Stashing in the middle of one loses its state.

## 2. Fetch and find the base branch

If the user named a base branch, set `BASE` to that and skip the detection.

```bash
git fetch origin --prune
BASE=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's@^origin/@@')
[ -z "$BASE" ] && git remote set-head origin --auto >/dev/null 2>&1 \
  && BASE=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's@^origin/@@')
[ -z "$BASE" ] && for b in main develop master; do
  git rev-parse -q --verify "origin/$b" >/dev/null && BASE=$b && break; done
echo "BASE=$BASE"; git log -1 --oneline "origin/$BASE"
```

`BASE` empty → stop and ask the user which branch is the main one. Shell
variables do not survive between blocks in every agent: carry `BASE` forward by
pasting its value into the later blocks.

## 3. Stash local changes, if any

```bash
git status --short
```

Empty → nothing to stash, go to step 5. Otherwise stash everything (staged,
unstaged and untracked; ignored files stay put) and show what went in:

```bash
git stash push --include-untracked -m "sync-up $(date +%F-%H%M) from $(git branch --show-current)"
git stash show --stat --include-untracked 'stash@{0}'
```

Read the diff too (`git stash show -p --include-untracked 'stash@{0}'`) so you
can tell the user in a line or two what the changes *do*, not just which files.

## 4. Are those changes already in the base branch?

A file counts as merged when its stashed content is exactly what `origin/BASE`
has now. This prints every file that is **not** merged:

```bash
BASE=<base>; S='stash@{0}'
git diff --name-only "$S^1" "$S" | while IFS= read -r f; do
  git diff --quiet "origin/$BASE" "$S" -- "$f" || echo "NOT MERGED: $f"; done
if git rev-parse -q --verify "$S^3" >/dev/null; then
  git ls-tree -r --name-only "$S^3" | while IFS= read -r f; do
    git diff --quiet "origin/$BASE" "$S^3" -- "$f" || echo "NOT MERGED: $f"; done
fi
echo done
```

- **Nothing printed** → all of it is already in the base branch. Drop it:
  `git stash drop 'stash@{0}'`. This is effectively permanent, so only do it
  when the check printed nothing.
- **Anything printed** → keep the stash. If the base branch changed the same
  files since, a file shows as not merged even when your part landed — say so
  if the diff suggests it, but do not drop it.

## 5. Create the fresh branch

```bash
BASE=<base>; NAME="wip/$(date +%m%d)-$(openssl rand -hex 2)"
git switch -c "$NAME" --no-track "origin/$BASE" && git log -1 --oneline
```

If the switch fails, the stash (if any) is still there — say so.

## 6. Report

A few short lines:

- the new branch name and the base commit it starts from
- local changes: none / stashed and dropped because already merged / stashed and
  kept — with what they did, the files, and `git stash pop` to get them back
- the old branch name, in case the user wants to go back to it

## When it breaks

- `fatal: 'origin' does not appear to be a git repository` → no `origin`
  remote. Ask which remote to use.
- `Could not read from remote repository` / auth errors on fetch → nothing was
  touched yet; tell the user to fix access.
- `fatal: a branch named '...' already exists` → random name collided; rerun
  step 5.
- `git stash show --include-untracked` unknown option → git older than 2.32;
  drop the flag and list untracked files with `git ls-tree -r --name-only
  'stash@{0}^3'`.
