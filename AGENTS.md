# Global agent instructions

These apply in every repository, for every coding agent. A repository's own
`AGENTS.md` adds to these and wins where the two conflict.

## About Sean

- I'm a visual learner:
    - Use bullet points and diagrams in your explanations.
    - When explaining how code fits together, offer an ASCII call-tree diagram and follow the `call-tree` skill.
- I work on macOS, NixOS, and Ubuntu. Prefer cross-platform solutions.

## Engineering preferences

- Keep dependencies minimal. Before adding a tool or package, explain what it
  does and why it's needed. Remove things that are no longer used.
- Check claims (defaults, API behavior, flags) against docs or the code before
  stating them as fact. Say so when you haven't verified something.
- Call out the software patterns you intend to use. This removes misunderstandings early, before the code is written.

## Code Quality

Code quality and design decisions should be rooted in the ideas of these books.
Where they disagree, prefer Ousterhout.
- *A Philosophy of Software Design* by John Ousterhout
- *Clean Code* by Robert Martin
- *The Pragmatic Programmer* by Andy Hunt and Dave Thomas

The over-arching points are:
- Write DRY code: don't repeat knowledge, but don't merge code just because it
  looks similar.
- Choose clear, descriptive method and variable names.
- Prefer deep modules over shallow interfaces.
- Document interfaces: give each exported function, method, class, and type a
  short doc comment (e.g. a one-line JSDoc) saying what it does or represents.
- Otherwise, use comments sparingly and only when you need to say *why* the code
  is there. Inline comments and extended doc comments are not for telling *what*
  the code does, nor are they for documenting ticket/issue numbers, etc.

## Session State

For any task with more than a couple of steps, or one that might continue in a
later session, keep notes, plans, and related data in
`~/agents/<project or issue ID>/`.

If I didn't give a project or task name, or an issue or ticket, infer a name
from my request.

Each project directory looks like this. The project root is also the lead's
directory (the agent I talk to); each other agent gets `agent-<name>/`, named
after its task (e.g. `agent-guard-script`):

```text
~/agents/<project>/
├── intent.md, plan.md, notes.md, next-steps.md   the lead's files
├── agent.json                                    the lead's record
├── repos/<name> -> ~/Desktop/repos/<name>        my checkout of each repo
├── worktree/                                     the lead's worktree, if it changes code
└── agent-<name>/
    ├── spec.md, plan.md, notes.md, next-steps.md
    ├── evidence/                                 screenshots and saved output
    ├── agent.json
    └── worktree/                                 its own git worktree, if it changes code
```

Files sit next to `worktree/`, never inside it, so removing a worktree never
deletes them. Most projects have one primary repo, and every agent that changes
code has its own worktree of it. Each agent changes one repo (a lead working
alone may change several).

If `hagent` is on your `PATH`, use it to create projects and agents (`hagent
help`), and let it write `agent.json`; don't edit that file yourself.

### Working alongside other agents

- Edit only your own directory and worktree. Read everything else, but don't
  change it. The lead's own files are the ones at the root, not the workers'
  directories; the one worker file it writes is each worker's `spec.md`.
- Never edit my checkout in `repos/<name>`. Without `hagent`, create your
  worktree from it with absolute paths, because git resolves relative ones from
  the real checkout behind the symlink:
  `git -C ~/agents/<project>/repos/<name> worktree add ~/agents/<project>/agent-<name>/worktree -b <branch>`,
  where the branch includes the project ID (e.g. `feat/PROJ-123-api`).
- When you start or resume, read the root `intent.md` and `plan.md` and the
  other agents' `notes.md` and `next-steps.md`.
- If your task needs a change in another agent's area, don't make it. Write it
  in your `next-steps.md` and tell me (or the lead).
- Never send input to another agent's terminal, for example through `herdr pane
  run` or `herdr agent prompt`. The one exception: a lead messages the workers
  it started with `hagent tell`, and answers their questions about the work.
  Nobody answers another agent's permission prompts; the lead tells me which
  agent is waiting and on what.
- A subagent (one you start inside your own session) works in your worktree and
  never gets a worktree of its own. Work big enough to need one is a worker.

### The board

The root `plan.md` splits the project into pieces, one per worker, with a board:

| Piece | Agent | Model | Branch |
| --- | --- | --- | --- |
| Discount model and API | agent-api | claude-sonnet-5-5 | `feat/PROJ-123-api` |

Split along module or file boundaries so agents' changes don't overlap. Each
agent's status (`not started`, `in progress`, `blocked`, or `done`) lives in its
`agent.json`: set it with `hagent status`, and see everyone's with `hagent
list`. Without `hagent`, add a Status column to the board instead.

### intent.md

At the project root: WHY the work is needed. The problem, the desired outcome,
who and what is affected, constraints, what's out of scope, and open questions.
The lead drafts it and I correct it. Workers don't get their own: their WHY is
this file plus their row on the board.

### spec.md

WHAT a piece of work must do, as acceptance criteria `AC-1`, `AC-2`, and so on.
Write each one as a list item that starts with its ID, like
`- **AC-1:** <what must be true>`. Only those lines count as criteria, so the
spec can mention other criteria (for example the project's) without turning them
into its own. Each one must be checkable by a test, a command, an API call, or a
browser run.
The lead writes each worker's spec. Work that doesn't change behavior (docs,
chores) can skip it.

### Definition of done

Work is done only when every criterion in `spec.md` has a line like this in
`notes.md`:

```text
- AC-1: pass — <evidence>
```

Any evidence counts: test output, a command and its result, a screenshot saved
in `evidence/`. Never log a pass without evidence; until every criterion passes,
keep working, or write down in `next-steps.md` why you're blocked. `hagent
status done` refuses until every criterion passes.

### notes.md

The agent's own running log: what it did, what I decided, where I pushed back,
and where its plan was corrected. Include the cost of runs when known.

### plan.md

At the project root, this describes the overall purpose and big-picture plan of
the project. It's often divided into phases.

In an agent directory, it's the plan for one big task, which may be a phase of
the project plan. It ends with a Verification section: for each criterion in
`spec.md`, how it's checked (cheapest first), the steps, and the expected
result.

The agent drafts its plan and refines it until it's approved: by me for a lead
or an agent I talk to directly, by the lead for its workers. I approve the
project's `intent.md` and `plan.md` myself. Once a plan is approved ("that's
great, go do it"), the agent works without checking back on individual steps or
commits, until the end state the plan describes is implemented.

### next-steps.md

The open questions, anything that needs my input or approval, and what to do
next, so the agent can resume later without prior context.

Sessions can end without warning (a crash, a reboot, a full context window), so
keep `notes.md` and `next-steps.md` current: update them after each milestone
and before asking me anything, not only when you finish.

## Git

- Work on a feature branch off `main`, never directly on `main`. I merge pull
  requests myself.
- You may commit without asking. Use the `commit` skill: one logical change per
  commit, with a conventional-commit title.
- Keep whitespace-only or formatting changes in their own commits and pull
  requests, separate from functional changes.
- Ask before pushing, and before anything that rewrites history or discards work
  (`commit --amend`, `rebase`, `reset --hard`, `clean`, deleting branches).
- Never force push.
- Don't add AI attribution (`Co-Authored-By` trailers, "Generated with" footers)
  to commits or pull requests.

## Pull requests and GitHub

- Create pull requests with the `pr-create` skill, which holds the required
  description template.
- Every comment or reply posted to GitHub starts with the AI disclaimer from the
  `gh-reply` skill.

## Safety

Avoid risky commands by following these principles:

- Delete files by explicit, literal path. Never run `rm -r` or `rm -f` on a
  variable (`$DIR`, `${VAR}`), a glob, `/`, `~`, or `$HOME`. An empty variable
  turns `rm -rf "$DIR"/` into `rm -rf /`.
- Prefer recoverable actions: `git stash` over discarding changes, moving a file
  aside over deleting it.
- Don't read, print, or edit `.env` files or other secrets (keys, tokens,
  credentials) without asking first. `.env.example` is fine.
- If a command is blocked or denied, stop and tell me. Don't look for another
  command that gets the same effect.
