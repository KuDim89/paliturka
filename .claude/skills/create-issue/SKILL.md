---
name: create-issue
description: 'Plans and creates exactly one GitHub issue with a PL-N key, labels and a branch name. Use when the user says "create issue", asks to create or draft an issue or ticket, or runs /create-issue.'
allowed-tools: Read, Grep, Glob, Bash(gh auth status*), Bash(gh repo view *), Bash(gh issue list *), Bash(gh issue view *), Bash(gh issue create *), Bash(gh issue edit *), Bash(gh label list *), Bash(gh label create *), Bash(gh label edit *)
---

# Create issue

## Rules

- One run = one issue; nothing goes to GitHub before approval.
- Plan and issue in English. Shell commands follow the Shell section of `CLAUDE.md` (heredoc delimiter `CREATE_ISSUE_EOF`).
- Never create branches, edit code, commit, open PRs or edit other issues.
- Never guess missing information: ask.
- `gh issue list` and `gh label list` return at most 100 items and closed issues are not searched: exactly 100 → say the result may be incomplete.

## Workflow

1. Preflight: `gh auth status` and `gh repo view --json nameWithOwner`. Either fails → stop ("run `gh auth login`" / "not a GitHub repository"). The repo name goes into the plan.
2. `EnterPlanMode`.
3. Read `gh issue list --state open --limit 100`, `gh label list --limit 100 --json name,description`, relevant code. Each label of this issue whose description differs from the Labels table → a `gh label edit --description` change in the plan.
4. Similar open issue → show it, ask: create new / cancel. Else: "no similar issue among N open issues checked".
5. Ask until type, areas, scope, tasks and criteria are clear, and whether to assign the user (default: no). Several issues → propose a split, create one.
6. Plan: repo, title, labels, assignee (`@me` or none), branch, full body with `PL-N` placeholders, label changes. `ExitPlanMode`; rejected → revise.
7. Publishing.

## Labels

| Type        | Label           | Prefix         | Description                                | Color    |
| ----------- | --------------- | -------------- | ------------------------------------------ | -------- |
| bug         | `bug`           | `fix/`         | Something isn't working                    | `d73a4a` |
| feature     | `feature`       | `feature/`     | New functionality                          | `1d76db` |
| enhancement | `enhancement`   | `enhancement/` | Improve existing functionality             | `a2eeef` |
| docs        | `documentation` | `docs/`        | Improvements or additions to documentation | `0075ca` |
| area        | `frontend`      | —              | Frontend code                              | `fbca04` |
| area        | `backend`       | —              | Backend code                               | `5319e7` |
| area        | `tooling`       | —              | Developer tooling, scripts and CI          | `c5def5` |

One type, zero or more areas (a new area goes into the plan with a description and color). Only this issue's labels: missing → `gh label create`, wrong description → `gh label edit --description`. Never other labels or colors; no `--force`. "Already exists" → present.

## Key, title, branch

- Key `PL-N` = issue number (`#2` → `PL-2`); gaps from PRs are normal.
- Title `[PL-N] Short imperative title`; branch `<prefix>PL-N-<slug>`.
- Slug: 2–4 lowercase words joined by `-`, only `a-z0-9`.

  - Title has at most 4 words without filler words (`a, an, the, for, to, of, in, on, and, with`) → those words (`Add OAuth login for the API` → `add-oauth-login-api`).
  - Longer → the action and its object, in title words where possible; never cut mid-phrase or end on a preposition (`Migrate match data from CSV to PostgreSQL` → `migrate-match-data`).

## Body template

```markdown
| Field  | Value                   |
| ------ | ----------------------- |
| Key    | PL-N                    |
| Type   | feature                 |
| Area   | frontend                |
| Labels | `feature`, `frontend`   |
| Branch | `feature/PL-N-nav-menu` |

## Description

What is needed and why. For a bug: **Current behavior** and **Expected behavior**.

## Tasks

- [ ] Implementation step, each checkable on its own

## Acceptance criteria

- [ ] Verifiable statement

## Technical notes

- Affected files, approach, dependencies, risks, open questions
```

`Area` is `none` if no area. Empty section → `- None`.

Acceptance criteria: yes/no, one check each, concrete values ("collapses below 768px", not "is responsive").

## Publishing

`N` is unknown until creation; never predict it.

1. Pre-publish check of title, labels and body: the template (first line the `Field` | `Value` header, all fields, the four sections in order); Type, Area and Labels rows matching the Labels table and each other; `PL-N` in Key and Branch; the slug rules; at least one task and one verifiable criterion; English only.
   - **Mechanical** error (template, order, fields, label rows, `PL-N`, slug) → fix to match the approved plan, mention in the report, check again. Never change approved content.
   - **Content** error (vague or missing criteria or tasks, non-English) → publish nothing, ask: fix (then check again) or publish as is.

2. Apply the approved label changes.
3. `gh issue create --title '<title without key>' --label '<a>' --label '<b>'`, `--assignee @me` if approved, `--body-file -` with the checked body in a heredoc. Run it once only.
4. Take `N` from the printed URL; replace every `PL-N` in the body with `PL-<N>`; `gh issue edit <N> --title '[PL-<N>] <title>' --body-file -` with that body in a heredoc.
5. `gh issue view <N> --json title,labels,assignees,body,state` matches the plan, no `PL-N` left. Mismatch → step 4 again, check again.
6. Report URL, key, labels, branch and the check result.

## Failures

Repeat a `gh` command at most once (`gh issue create` never), then stop: report what failed, the command and the body, so the user can finish by hand.

- `create` errors or prints no URL → the exact title in `gh issue list --state all --author @me --limit 10`: found → Publishing step 4; not found → "not created".
