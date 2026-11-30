---
name: do-issue
description: 'Works on one GitHub issue end to end: reads it, agrees a step-by-step plan, creates or switches to the issue branch, implements with tests, verifies against the acceptance criteria and loops plan → fix → retest (max 3 cycles); then ticks the verified checkboxes and reports. Use when the user says "do issue", "do-issue PL-N", "work on issue", "візьми ішью", "виконай ішью", "зроби ішью", or runs /do-issue. Not for creating issues (create-issue) or commits and PRs (ship-pr).'
---

# Do issue

A step that names a file in `references/`: read it before that step, on every run, never from memory. It wins over this file.

## Rules

- Plans (implementation, fix, the 3-cycle summary) are in the language the user writes in; code, comments, file names and commands in English.
- Nothing changes (code, git, GitHub) before the plan gate approves the plan, except `sync-branch` in step 3 after an explicit yes.
- Never guess: ask. An open decision from `CLAUDE.md` touched by the issue → remind the user, decide it together first.
- Follow `CLAUDE.md` and `.claude/rules/*`; its Definition of done sets the required tests and checks.
- Never commit, push, open PRs or close the issue. Edit the issue only to tick checkboxes (`references/checkboxes.md`).
- Never claim a check passed unless it was run and passed. A manual check passes only on the user's explicit yes.
- Significant deviation from the approved plan → stop and re-plan (`references/deviations.md`).
- At most 3 fix cycles, then stop and decide together (step 9).
- Long-running processes only in the background, always stopped (`references/dev-server.md`).
- Never delete branches, reset, rebase or pull on your own (rebase: `sync-branch` after a yes).
- Monitor and TaskStop may be deferred tools: load them with ToolSearch first.
- Shell commands follow the Shell section of `CLAUDE.md`.
- Plan mode's plan file (outside the repo): never copy it into the repo, issue or PR, use it for resume, or delete it.

## Plan gate

Every plan (first, deviation re-plans, fix plans): in plan mode already, or `EnterPlanMode`. Ask until it is clear, post the plan, approval via `ExitPlanMode`; rejected → discuss, revise, repeat. `EnterPlanMode` missing, failing, declined or unusable → read `references/plan-gate-fallback.md`.

## Workflow

1. **Argument**: `PL-N`, `#N` or `N` → issue number N. Missing or invalid → ask.
2. **Preflight**, before any planning. Any failure → stop with a clear message.
   - `gh auth status`; `gh issue view N --json number,title,state,body,labels,url`. Not found, or `url` has no `/issues/` (a PR) → stop. Closed → ask whether to continue.
   - Issue branch from the Branch field. Missing → derive it by the create-issue rules and confirm with the user.
   - `git status`: a merge, rebase, cherry-pick or revert in progress → stop.
   - `git status --porcelain --untracked-files=no` not empty off the issue branch → list the files, stop: "commit or stash them yourself, then run do-issue again". On the issue branch they are work in progress. Untracked files → a note.
3. **Resume and branch state** → read `references/branch-and-resume.md`. Result: fresh start, or Continue / Plan anew / Stop; stale-branch warnings.
4. **Understand**: the issue (all sections), `CLAUDE.md`, the relevant rules and code; `docs/product.md` for a `frontend` or `backend` issue; on Continue, the existing diff. Open the plan gate. Ask until scope, approach and every criterion are clear. Nothing unclear → "the issue is clear, no questions".
5. **Plan**, short and step by step:
   - Goal: what and why. Branch.
   - Steps, each naming the issue Task(s) it covers; on resume marked done / partly done / to do.
   - **Tests** (required): the tests the Definition of done requires, which criterion each test checks, the rest "manual" with how. No tests needed or no tooling → say why. No new test framework or dependency without approval.
   - Checks to run.
   - Other Definition of done items: README and `CLAUDE.md` Commands, the Status line, new screens in both languages and themes, a decided open decision moved.

   Approve through the plan gate.

6. **Branch** → read `references/branch-and-resume.md`, section "Switching".
7. **Implement** step by step, the planned tests with the code they cover; track progress with tasks. Any doubt about deviating → read `references/deviations.md`.
8. **Verify** → read `references/verification.md`; read `references/dev-server.md` before running the app.
9. **Fix loop**:
   - **Mechanical fixes**, no plan and no cycle, but in the report: linter autofix (`--fix`), Prettier formatting, a missing or unused import, an obvious typo. Only when they change no behavior, tests or test expectations, only in files changed for this issue. One try, then rerun the failed check. Still failing, touching behavior, or any doubt → a regular fix.
   - **Regular fix**: list the problems, plan gate with a plan titled "Fix cycle k/3", fix (a regression test per bug where possible), back to step 8.
   - After cycle 3 still failing → stop changing things. Summary: what each cycle tried, what still fails and why (guesses marked), options: narrow the scope, split the issue (create-issue), change the approach, or 3 more cycles. Nothing changes until the user chooses.
   - The counter lives only in the session; a resumed run starts at cycle 1 and says so.
10. **Review**: run the `do-code-review` skill, passing the issue key and title, its acceptance criteria, the agreed plan and the approved deviations. Show its report as the skill says. Findings the user wants fixed go through step 9, then steps 8 and 10 run again, so the reported code is the checked code. Do not commit.
11. **Checkboxes** → read `references/checkboxes.md`.
12. **Report** (see Report).

## Report

Status first: **Done** (every criterion passed); **Done except manual checks** (the unverified items with their steps; a rerun asks again and ticks them); **Stopped** (fix-cycle ceiling, user stop, failure: the step and why, what is and isn't done, the changes stay uncommitted on the branch and a rerun resumes from them).

Then: issue URL, branch, plan-gate mode; files changed, tests added or updated; each script of the last `pnpm check` (passed / failed / not run) and `pnpm test:e2e` if run; the review verdict, findings and which were fixed; each criterion (passed automatically / manually, failed, unverified); re-plans, small deviations, mechanical fixes; servers started and stopped; checkboxes ticked and left unticked with the reason; next step: `ship-pr`.

Repeat a `gh` or `git` command at most once, then stop and give it for a manual run.
