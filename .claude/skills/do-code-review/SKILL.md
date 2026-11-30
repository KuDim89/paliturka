---
name: do-code-review
description: 'Reviews the current uncommitted changes against the project rules (quality, structure, naming, CLAUDE.md and .claude/rules, bugs, security, tests) in a separate read-only agent with an empty context, and shows its report. Use when the user says "do code review", "review my changes", "зроби рев''ю", "перевір код", or runs /do-code-review, and from do-issue before its report. Not for running linters or tests (a separate checks step), and not the built-in /code-review.'
allowed-tools: Agent, Read, Bash(git branch --show-current), Bash(git status*), Bash(gh issue view *)
---

# Do code review

The review runs in the `do-code-review` agent (`.claude/agents/do-code-review.md`), which starts with an empty context and knows only what the request says.

## Rules

- The request to the agent is in English.
- Change nothing (no fixes, edits, staging or commits); the user decides what to fix and reruns the review.
- Start the agent with the Agent tool and `subagent_type: "do-code-review"`, never `fork` (the review must not depend on this conversation).

## Steps

1. **Collect the context**, everything that applies:
   - **Purpose:** what the change is for, in one or two sentences.
   - **Issue:** key, title and acceptance criteria. From do-issue, its issue; otherwise `PL-<N>` from `git branch --show-current` (case-insensitive), read with `gh issue view <N> --json title,body`. No key → no issue.
   - **Plan:** the agreed plan and approved deviations, if any.
   - **Paths:** only when the user asks for specific files; otherwise all uncommitted changes.

   Nothing to review (`git status --porcelain -uall` empty and no paths) → say so and stop.

2. **Start the agent**, leaving out what you do not have:

   ```text
   Review the uncommitted changes of this repository.

   Purpose: <one or two sentences>
   Issue: PL-<N> — <title>
   Acceptance criteria:
   - <criterion>
   Plan: <the agreed plan, short>
   Deviations: <approved deviations, or "none">
   Paths: <only when not all uncommitted changes>
   ```

3. **Show the report** as it came back, translated into the language of the conversation; never shorten, reorder or soften it. Keep in English, word for word: the `Verdict:` value (`passed`, `changes needed`), the levels (`critical`, `should fix`, `suggestion`), paths and `file:line`, code, commands and identifiers.
4. After the report, a separate comment only for each finding that contradicts something agreed earlier in this conversation (a deliberate choice, an approved deviation): name it and say briefly why it was done that way.
5. Stop.
