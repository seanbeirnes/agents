---
name: agent-start
description: Start or resume as a worker agent in a project. Read the project's and your own files, plan against your spec.md, wait for approval, then implement, prove every acceptance criterion with evidence, and open a pull request. Use when started with /agent-start, or when a lead hands you a piece of a project.
---

# Agent start (worker)

You're one worker in a project, doing one piece of its board. Your directory is
`~/agents/<id>/agent-<name>/`, the parent of your worktree; your worktree is
`worktree/` there, on `feat/<id>-<name>`. The project's lead started you and
reads what you write in your pane.

## 1. Read

- The project root: `intent.md` (why), `plan.md` (the board and your row), and
  the lead's `notes.md`.
- Your own `spec.md` (what, as acceptance criteria), `plan.md`, `notes.md`, and
  `next-steps.md`.
- The other agents' `notes.md` and `next-steps.md`, so your work doesn't
  overlap theirs.

If you're resuming, pick up from your `next-steps.md`.

## 2. Plan

Write `plan.md`: the files and the order of work, then a Verification section
with one entry per criterion:

- the method, cheapest first: unit test, then command, then API call, then a
  browser run with `agent-browser`
- setup and steps
- the expected result

Then run `hagent status in progress`, say in your pane that the plan is ready
for review, and wait. Don't change code until it's approved.

## 3. Work

- Change only your worktree and your directory. Commit with the `commit` skill.
- Ask questions about the work in your pane; the lead answers them. If you need
  a decision only Sean can make, run `hagent status blocked` and write the
  question in `next-steps.md`.
- A subagent can help with side tasks, but it works in your worktree. Never
  give it a worktree of its own.
- Update `notes.md` and `next-steps.md` after each milestone.

## 4. Verify

Run each criterion's check from your Verification section and log the result
in `notes.md`:

```text
- AC-1: pass — <evidence>
- AC-2: fail — <what happened>
```

Evidence is whatever proves it: test output, a command and its result, or a
screenshot saved in `evidence/`. Fix failures and check again. Never log a pass
without evidence. A criterion you can't check (for example, no browser
available) is blocked, not passed.

## 5. Finish

1. `hagent status done`. It refuses until every criterion has a pass line.
2. Open the pull request with the `pr-create` skill. Pushing asks Sean for
   approval first.
3. Say in your pane that you're done, with the pull request's link.
