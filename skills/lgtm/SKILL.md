---
name: lgtm
description: Ship the current branch end to end — open a pull request if there isn't one, review the code against this repo's own conventions, wait for CI to go green, then merge. Use when the user says "lgtm", "ship it", "ship this", "merge this", "open a PR and merge when green", or otherwise asks to take a finished change all the way to merged.
---

# lgtm — take the branch all the way to merged

Four steps, in order, no skipping: **PR → review → green CI → merge.**

The merge is the only irreversible part, and every gate before it exists to
protect it. Never merge with a failing check, an unaddressed review finding, or a
question you have not asked. When something blocks, stop and report — do not work
around it.

Needs the [GitHub CLI](https://cli.github.com), authenticated (`gh auth status`).
If it is missing or logged out, say so and stop; everything here runs through it.

## 1. Look before doing anything

```bash
git status --short
git log --oneline origin/HEAD..HEAD
gh pr view --json number,url,state,isDraft,baseRefName,author,reviewDecision,mergeable,mergeStateStatus
```

`gh pr view` with no argument resolves the PR for the current branch, and fails
plainly when there is none — that is your "no PR yet" signal, not an error to
report. Re-run it whenever you need the truth again; it is cheap, and the state
moves under you while CI runs.

## 2. Get a PR open

Only do the parts that are actually missing.

- **On the default branch** — the commits are on `main`/`master`. Create a branch
  (`git switch -c <name>`) before anything else, named the way this repo's
  branches are named.
- **Uncommitted changes** — read the diff. Commit what belongs to this change, in
  the repo's commit-message style (`git log` is the style guide). If some of it is
  clearly unrelated, ask rather than sweeping it in.
- **Unpushed commits** — `git push -u origin <branch>`.
- **No PR** — open it:

  ```bash
  gh pr create --base <default-branch> --title "..." --body "..."
  ```

  Follow `.github/pull_request_template.md` if it exists — fill the template in,
  do not delete it. Otherwise: a title in the repo's style, and a body saying what
  changed and why, plus how it was verified. Base it on the whole branch diff
  (`git diff <default-branch>...HEAD`), not just the last commit.
- **Draft PR** — the user asking to ship it means ready: `gh pr ready <number>`.
  Say that you did.

If a PR already exists and is current, this step is a no-op. Say so and move on.

## 3. Review the code, the way this repo reviews code

Review the **whole PR diff** (`git diff <base>...HEAD`), not just your last edit —
you are the reviewer of record here, including for code you wrote yourself.

Find the repo's own standard first, and prefer it over your defaults:

1. A review command or skill the repo ships — `.claude/skills/*review*`,
   `.claude/commands/*review*`, `.agents/`, or one documented in
   `CONTRIBUTING.md`. Use it.
2. The conventions in `CLAUDE.md` / `AGENTS.md` / `CONTRIBUTING.md` /
   `.github/pull_request_template.md` — checklists there are the repo telling you
   what it cares about.
3. Failing both, your host's built-in review (in Claude Code, the `code-review`
   skill) plus the strongest signal available: how the surrounding code is
   already written.

Then **act on what you find**. Fix the real findings, commit, push, and let CI
restart — that is why this comes before step 4 rather than after. Report findings
you deliberately did not fix, and why. If a finding calls the change itself into
question, stop and ask; do not merge something you just argued against.

Also run the repo's tests and linter locally when the change is non-trivial and
the commands are obvious from the repo. Cheaper than a red CI run.

## 4. Wait for CI

```bash
gh pr checks <number> --watch --fail-fast
```

Run it **in the background** (Claude Code: `run_in_background: true`) — it blocks
until the checks settle, and you are notified when it exits. Exit 0 means green;
non-zero means something failed, and the output names it.

Two traps:

- **Straight after a push it can exit non-zero with "no checks reported"** — the
  workflows have not registered yet. That is indistinguishable from a repo with no
  CI at all, so wait ~30s and run it again before concluding either way. A repo
  that genuinely runs no checks is fine: note it and go on.
- **`--watch` on a PR whose checks are already finished** returns immediately —
  which is right, but check *whose* run it reported. After pushing a fix, make
  sure the run you are reading is the new one (`gh pr checks` shows the head
  commit's checks; `git rev-parse HEAD` if in doubt).

On failure: pull the log (`gh run view <run-id> --log-failed`, or open the URL in
the output), fix the cause, push, and watch again. Never merge around a red check.
If the failure is unrelated to this change — flake, broken base branch, missing
secret — say so and ask, rather than retrying forever.

## 5. Merge

Re-read the state first; CI going green is not proof the PR is still mergeable.

```bash
gh pr view <number> --json mergeable,mergeStateStatus,reviewDecision
gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed
```

- `mergeable: CONFLICTING` — rebase or merge the base in, push, back to step 4.
- `mergeStateStatus: BEHIND` — `gh pr update-branch <number>`, back to step 4.
- `reviewDecision: CHANGES_REQUESTED` — a human blocked it. Stop.
- `reviewDecision: REVIEW_REQUIRED`, or `mergeStateStatus: BLOCKED` — the repo
  requires an approval you cannot give yourself. Stop, tell the user, and offer
  `gh pr merge <number> --auto --squash` so it lands once someone approves.

Then merge with a method the repo actually allows — prefer squash when it is
allowed and the history is squashed, otherwise match what the history looks like:

```bash
gh pr merge <number> --squash --delete-branch
```

Afterwards `git switch <default-branch> && git pull`, then report the PR URL, the
merge commit, and what happened at each gate in a few lines.

## Stop and ask when

- The PR is **not yours** (its author is not the authenticated user, `gh api user
  -q .login`) — never merge someone else's PR on your own initiative.
- The review found something you believe should block the merge.
- CI is red for reasons outside this change.
- The repo requires an approval, or a human requested changes.
- The branch is conflicted, far behind, or the diff contains something the user
  clearly did not intend to ship — secrets, debug code, unrelated files.

Everything else is yours to carry through without checking in: the user said
lgtm, so the merge itself is authorized.
