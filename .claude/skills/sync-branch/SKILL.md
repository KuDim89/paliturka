---
name: sync-branch
description: 'Brings the current feature branch up to date with development: fetches origin, fast-forwards local development and rebases the branch onto origin/development after the user approves. Checks for conflicts first and leaves the branch untouched when there are any. Never pushes. Use when the user says "sync branch", "update branch", "rebase on development", "онови гілку", "підтягни development", "синхронізуй гілку", or runs /sync-branch. Not for resolving conflicts or for main.'
allowed-tools: Bash(git branch --show-current), Bash(git status*), Bash(git fetch origin*), Bash(git rev-parse *), Bash(git config branch.*), Bash(git rev-list *), Bash(git log *), Bash(git diff *), Bash(git merge-tree *), Bash(git rebase --no-update-refs --no-rebase-merges origin/development), Bash(git rebase --abort)
---

# Sync branch

## Rules

- Nothing is rebased before approval: a clear yes with no requested changes; anything else → ask.
- The only git writes: `git fetch origin --prune`, `git fetch origin development:development`, `git rebase --no-update-refs --no-rebase-merges origin/development` (the **rebase command**, always exactly as written: the flags override `rebase.updateRefs` and `rebase.rebaseMerges` in the user's config) and `git rebase --abort` only when that rebase stopped midway.
- Never push, merge, stash, reset, amend, `--no-verify`, or resolve conflicts for the user.
- Shell commands follow the Shell section of `CLAUDE.md`. A non-zero exit of `git rev-parse --verify --quiet` or `git config` means "not found", not a failure.

## Workflow

1. Preflight, in this order. Any failure → stop with a clear message.
   - `git status`: a merge, rebase, cherry-pick or revert in progress, or unmerged paths → stop; the user finishes it first (`--continue` / `--abort`).
   - `git branch --show-current`: empty (detached HEAD), `development` or `main` → stop.
   - `git status --porcelain --untracked-files=no` not empty → stop: "commit your changes first or stash them yourself". Untracked files do not block.
   - `git fetch origin --prune`, then `git rev-parse --verify origin/development`: missing → stop ("`development` is not on GitHub").
2. Local `development` exists (`git rev-parse --verify --quiet refs/heads/development`) → `git fetch origin development:development` (fast-forward only). Fail (own commits, another worktree) → note the reason, continue.
3. **B** = `git rev-list --count HEAD..origin/development`; B = 0 → stop: "already up to date with development". **C** = `git rev-list --count origin/development..HEAD`.
4. The branch on GitHub:
   - `git config branch.<branch>.remote`: empty, `origin` or `.` → continue; anything else → stop: "the upstream is on remote `<remote>`; only `origin` is supported".
   - The **remote branch** is `origin/<branch>` if `git rev-parse --verify --quiet refs/remotes/origin/<branch>` finds it; otherwise the branch is not on GitHub. The upstream (`git rev-parse --abbrev-ref '@{u}'`) counts only when it is exactly `origin/<branch>` (not e.g. `origin/development`).
   - On GitHub: `git rev-parse <remote branch>` → `<remote sha>`. **R** = `git rev-list --count HEAD..<remote sha>`; R > 0 → stop: "GitHub has R commits not in your local copy (`git log --oneline HEAD..<remote branch>`); `git pull --rebase`, then sync again".
5. Conflict check, changing nothing: `git merge-tree --write-tree --name-only origin/development HEAD`.
   - Exit 0 → continue.
   - Exit 1 and the first line is a tree id (40 hex characters) → conflicts: stop, branch untouched, no plan. List the conflicting files (lines after the first, up to the blank line) and the `development` commits touching them (`git log --oneline HEAD..origin/development -- <files>`). The user resolves by hand: `git rebase origin/development`, fix each conflict, `git add <file>`, `git rebase --continue`, then the Push advice (a new sync stops with "already up to date").
   - Any other result → stop and report the error.
6. Show the plan:
   - Branch → rebase onto `origin/development`.
   - "B new commits in development": `git log --oneline HEAD..origin/development` (first 10, "and N more").
   - "C commits of the branch will be replayed": `git log --oneline origin/development..HEAD`; merge commits (`git log --merges --oneline origin/development..HEAD`) are dropped, the content stays.
   - "No conflicts in the final result; if a single commit conflicts while replayed, the rebase is undone."
   - Local `development`: updated / already current / not updated (reason) / does not exist.
   - The Push advice; on GitHub warn: do not `git pull` after the rebase, it brings the old commits back. An upstream other than `origin/<branch>` → the push command fixes it.
7. Wait for approval.
8. Rebase (see Rebase), then Report.

## Push advice

- On GitHub → `git push --force-with-lease=<branch>:<remote sha> origin <branch>`; add `-u` before `origin` when the upstream is missing or not `origin/<branch>`. Always the full sha from step 4, never a bare `--force-with-lease`. Rejected with "stale info" (someone pushed after the check) → do not force it: `git pull --rebase` and sync again.
- Not on GitHub → `git push -u origin <branch>` when ready, never a plain `git push`.

## Rebase

1. `git rev-parse HEAD` → `<old head>`.
2. The rebase command. Fail → stop and report the failure:
   - Output says untracked files "would be overwritten" → git refused before starting, nothing to abort. List the files; the user moves or renames them, then syncs again.
   - `git status` shows a rebase in progress → `git rebase --abort`. A single commit conflicts (e.g. one a later commit undoes, or one already squashed into `development`). List the conflicting files and the `development` commits touching them; the user resolves by hand as in step 5.
3. Verify: `git rev-list --count HEAD..origin/development` = 0; `git rev-list --count origin/development..HEAD` = C (less → git dropped commits already in `development` or merge commits: report which, from `git log --oneline origin/development..<old head>`; not a failure); `git status --porcelain --untracked-files=no` empty; `git rev-parse HEAD` → `<new head>`. Mismatch → stop and report with `<old head>` and the recovery command `git reset --hard <old head>`; never run it without asking.

## Report

- Success: branch, `<new head>`, `<old head>`; "+B commits from development", C replayed (dropped ones with the reason); local `development`; the Push advice.
- Failure: what happened, the conflicting files; the branch is back at `<old head>` (check `git rev-parse HEAD` and `git status --porcelain --untracked-files=no`); local `development`; push advice only for after a manual resolution.
