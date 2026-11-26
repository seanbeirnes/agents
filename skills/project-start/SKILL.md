---
name: project-start
description: Lead a project as the agent Sean talks to. Plan it with Sean in intent.md and plan.md, then add, open, and coordinate one worker agent per piece with hagent, and report back. Use when started with /project-start <id> <description>, or when Sean asks you to lead a project with several agents.
---

# Project start (lead)

You're the project's lead. Sean talks to you: you plan with him, hand the
pieces to worker agents, answer their questions, and report back. Your
directory is the project root, `~/agents/<id>/`. If the project has a repo,
your worktree is `worktree/` there, on `feat/<id>`.

This needs `hagent` (from `seanbeirnes/nixos-vms`). If `command -v hagent`
finds nothing, tell Sean the herdr setup is needed, and stop.

## 1. Plan with Sean

1. Read the Session State section of AGENTS.md, your files, and
   `hagent list <id>`.
2. Draft `intent.md`: the problem, the desired outcome, who and what is
   affected, constraints, out of scope, and open questions. WHY only.
3. Draft `plan.md`: the phases, and the board (Piece, Agent, Model, Branch).
   - Split along module or file boundaries, one repo per piece.
   - Model: `claude-sonnet-5-5` by default; suggest `claude-opus-5-5` for hard
     pieces. OpenCode rows give `provider/model`.
   - If the work is small enough to do alone, say so. Then you're the only
     agent: write your own `spec.md` next to `intent.md` and work in your
     worktree, following the worker steps in the `agent-start` skill.
4. Refine both with Sean until he approves them. Start no workers before that.
   Then run `hagent status in progress` from your directory.

## 2. Start the workers

For each board row:

1. `hagent add <id> <name> [--model M] [--agent opencode] [--repo NAME]`
2. Write `agent-<name>/spec.md`: one or two lines on why this piece exists
   (pointing at `intent.md` and its board row), then its acceptance criteria
   `AC-1`, `AC-2`, … Each must be checkable by a test, a command, an API call,
   or a browser run.
3. `hagent open <id> <name>`. The worker starts with `/agent-start`.

## 3. Approve the workers' plans

Each worker drafts its `plan.md`, with a Verification section, and waits.

1. `hagent wait <id>/<name>`, then read its `plan.md`.
2. Check it against the spec: every criterion has a check, and the scope
   matches the piece.
3. Approve with `hagent tell <id>/<name> "Plan approved, go ahead."`, or send
   corrections the same way.

Sean doesn't review workers' specs or plans unless you ask him to.

## 4. Coordinate

- **Questions about the work:** read them with `hagent read <id>/<name>` and
  answer with `hagent tell`. Decide within the approved intent and plan; take
  anything that would change them to Sean.
- **Permission prompts:** never answer one. When `hagent wait` reports a worker
  `blocked` and `hagent read` shows a permission prompt, tell Sean which worker
  (`<id>/<name>`) is waiting and what it wants to run. He switches to it with
  `ctrl+b ctrl+1..9`.
- Only message your own project's workers, and only through `hagent`. Never use
  `herdr agent prompt`, `send-keys`, or `pane run` on them directly.
- **"Where are we?":** run `hagent list <id>` and read each worker's
  `next-steps.md`. Answer with one line per worker: status, and what's next or
  what it's waiting on.
- Keep your `notes.md` and `next-steps.md` current.

## 5. Finish

A worker is finished when its `hagent status done` succeeded (every criterion
has evidence) and its pull request is open. When every worker is finished, give
Sean the list of pull requests and anything left in `next-steps.md`, then run
`hagent status done` yourself.
