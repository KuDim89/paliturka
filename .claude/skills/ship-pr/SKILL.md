---
name: ship-pr
description: 'Ships a finished feature branch end to end: checks that the branch has changes, then commits them (the Commits section of CLAUDE.md), runs sync-branch when development has new commits, pushes the branch and runs create-pr, asking for approval before every step. Stops when the branch is empty or any step stops. Use when the user says "ship", "ship pr", "ship it", "доставь код", "відправ гілку", "зроби все до PR", or runs /ship-pr. Not for release PRs (that is release-pr).'
allowed-tools: Skill, Bash(git branch --show-current), Bash(git status*), Bash(git diff *), Bash(git add -- *), Bash(git fetch origin*), Bash(git rev-parse *), Bash(git rev-list *), Bash(git log *), Bash(git config branch.*), Bash(git push -u origin *), Bash(git push --force-with-lease=*)
---

# Ship PR

Steps: **1 Commit**, **2 Sync** (sync-branch), **3 Push**, **4 PR** (create-pr). Sub-skills run through the Skill tool, under their own rules.

## Rules

- Before every step, a gate: «Step N/4: <what will happen>. Continue?». Only a clear yes with no requested changes goes on; anything else stops the run. A sub-skill's approvals come in addition.
- A step that stops or fails stops the run, unless this file says to continue.
- The only git writes of this skill itself are the commits in Commit and the pushes in Push. Never plain `--force`, `--no-verify`, merge, reset, stash or deleting branches.
- Shell commands follow the Shell section of `CLAUDE.md` (the push output goes to a log).

## Workflow

1. Preflight. Any failure → stop with a clear message.
   - `git status`: a merge, rebase, cherry-pick or revert in progress, or unmerged paths → stop.
   - `git branch --show-current`: empty (detached HEAD), `development` or `main` → stop.
   - `git fetch origin --prune`, then `git rev-parse --verify origin/development`: missing → stop ("`development` is not on GitHub").
   - **D** = the lines of `git status --porcelain -uall`; **C** = `git rev-list --count origin/development..HEAD`; **B** = `git rev-list --count HEAD..origin/development`.
   - D empty and C = 0 → stop: "nothing to ship: no uncommitted changes and no commits ahead of development".
   - Show the branch, D, C and the steps, marking skipped ones.
2. **Commit**. D empty → "Step 1 skipped: nothing to commit". Otherwise gate, then the Commits section of `CLAUDE.md`: read `git diff HEAD --stat` and the new files, show each planned commit (files, full message), commit each after its own yes. Then `git status --porcelain -uall` must be empty; if not, stop and list the files to commit or remove.
3. **Sync**.
   - B = 0 → "Step 2 skipped: already up to date with development"; **rebased** = no. Do not load sync-branch.
   - B > 0 → gate, then `sync-branch`. Rebased → **rebased** = yes, and `<remote sha>` from its push command if the branch is on GitHub. "Already up to date" → **rebased** = no, go on. Any other stop → stop the run.
4. **Push** (see Push).
5. **PR**. Gate, then `create-pr` (its own plan, maybe a squash, then a switch to `development`).
6. Report.

## Push

Decide the command first, then show it in full in the gate.

1. `git config branch.<branch>.remote`: empty (non-zero exit), `origin` or `.` → continue; anything else → stop: "the upstream is on remote `<remote>`; only `origin` is supported".
2. `git rev-parse --verify --quiet refs/remotes/origin/<branch>`:
   - Not found → `git push -u origin <branch>`.
   - Found → **U** = `git rev-list --count HEAD..origin/<branch>`.
     - U = 0 → `git push -u origin <branch>` (sets the upstream create-pr needs).
     - U > 0, **rebased** = yes → `git push --force-with-lease=<branch>:<remote sha> -u origin <branch>` with the full sha from sync-branch, never a bare `--force-with-lease`. Warn in the gate that the branch history on GitHub is rewritten.
     - U > 0, **rebased** = no → stop: "GitHub has U commits on this branch that are not in your local copy (`git log --oneline HEAD..origin/<branch>`); run `git pull --rebase`, then ship-pr again".
3. Gate, then run it once. Rejected (e.g. "stale info") → stop, never repeat or force it: `git pull --rebase`, then ship-pr again.
4. Verify: `git rev-parse HEAD` equals `git rev-parse origin/<branch>`, and `git rev-parse --abbrev-ref '@{u}'` is `origin/<branch>`. Mismatch → stop and report.

## Report

Each step: done / skipped (why) / stopped (why) / not run; commit hashes and subjects; sync result; the push command; PR URL and title; the current branch (`git branch --show-current`). Stopped → the step, the reason and what to do before running again; done steps are not undone.
