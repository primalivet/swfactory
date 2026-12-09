# Glossary

These are the words this repo uses for its factory and its product. Use them,
and only them, in code, docs, issues and prompts.

Each heading is one term. Terms are in alphabetical order within each section.

## Software factory

### Agent

A language model run with tools on one task. In this factory an agent fills a
station (triage, plan, build or review); it never decides whether its own work
is accepted.

### Approver

A human allowed to make decisions the factory will not make alone: approving a
plan, adding `intent-change`, merging. Agents and bots can never act as one.

### Benchmark

A fixed task, scored by hidden tests, run against several models or prompts.
It measures an agent before the factory trusts it at a station.

### Blocked

The state of a work item that cannot move on until a human answers a question.
Triage sets it instead of guessing when the item is unclear.

### Check

One command that passes or fails, such as typecheck, the architecture rules or
the black-box tests. Checks give the agent feedback inside the loop. They run
again in CI (continuous integration: the checks GitHub runs on every pull
request).

### Dark

A factory where no human reads the diffs (the line-by-line code changes).
Work goes from queue to release on automated gates alone. This factory moves
toward that goal one station at a time.

### Escape

A defect that got past every gate and was found later, for example by the
monitor. Each escape is answered by changing the factory (a gate, prompt or
rule), not only the code.

### Factory

The whole system that turns work items into released software: queue, stations,
gates, deploy and monitor, connected so the output feeds back as new work.

### Gate

A required check a change must pass before it moves on, such as a green CI run
or the protected-paths rule. A check gives feedback; a gate decides.

### Harness

The walls around a loop: its own worktree, the tools it may use, the files it
may not change, and its budget. The harness makes cheating hard instead of
hoping the agent won't.

### Hidden test

A test the agent can neither see nor change. The benchmark uses it to score
work, so the agent cannot tailor its code to the test.

### Intent

What the product should do, written down by humans: the spec and the
acceptance criteria of a work item. Agents build to it but may not rewrite it.

### Light

A factory where humans keep judgment at chosen points, here plan approval and
merge. It is cheaper to trust than a dark factory, and slower to run.

### Loop

One agent working on one task: act, run the checks, feed failures back, repeat
until green or out of budget. The loop, not the agent, runs the checks.

### Monitor

A scheduled job that tests the released product from the outside. A failure
opens a new work item, which closes the factory's feedback loop.

### Oracle

The tests that decide whether the product does what the intent says, and that
the agent may not change. Here: the black-box tests in `tests/blackbox/`, which
run the CLI as a user would and never look at its code.

### Plan

A short description of how a work item will be done, posted on the issue by
the plan station. A human approves it before any code is written.

### Preflight

Running the checks on the untouched code before the agent starts. If they
fail, the run stops, so the agent is never blamed for, or tempted to fix, a
broken environment.

### Queue

The ordered list of work items waiting for the factory. Here: GitHub issues,
with `factory:*` labels as their state.

### Release

A built, versioned copy of the product, made from `main` when all checks pass.
Here: a GitHub Release with `todo.tar.gz`.

### Review

Judging a change against its plan and the intent before merge, by a human or a
review agent. Its main question: could a wrong implementation pass these tests?

### Skeleton

The whole pipeline built first with simple or manual stations, then improved
one station at a time. Also called a walking skeleton.

### Stage

One step in how this repo was built, recorded in `docs/stages/`. Each stage
note says what was added, what was measured and what it left open.

### Station

One job in the factory: triage, plan, build, review, deploy or monitor. A
station is done by a human, an agent or a script, and can be automated on its
own.

### Triage

The station that decides whether a work item is clear, in scope and not a
duplicate. The result is a plan or a question.

### Trust root

A file that decides how agent work is judged, or what runs with which rights.
Changing one needs an approver's `intent-change`, because an agent that edits
it can rewrite the rules for its own work.

### Work item

One unit of requested change: a problem, the desired behavior and acceptance
criteria. Here: a GitHub issue made from the change template.

### Worktree

A separate checkout of the repo for one run. Parallel runs cannot see or break
each other's changes.

## Domain

### Add

Create a new todo with the given text. It gets the next id and starts open.

### Clear

Remove every done todo and keep the open ones. Ids of removed todos are not
reused.

### Done

The state of a todo that is finished. `todo done <id>` sets it, also when the
todo is already done (`complete` in the domain code).

### Edit

Replace a todo's text. Its id and done state stay the same.

### Error

A failed command: `error: <message>` on stderr, nothing on stdout, exit code 1.
Every error the product can give is listed in `app/SPEC.md`.

### Id

A todo's number: a positive integer, assigned increasing from 1 and never
reused. Anything else given as an id is an invalid id.

### List

All todos in id order. Each one shows as `[ ] <id> <text>` when open or
`[x] <id> <text>` when done.

### Open

The state of a todo that is not done. `todo undone <id>` sets it (`reopen` in
the domain code).

### Remove

Delete one todo by id (`todo rm`). Its id is not reused.

### Spec

`app/SPEC.md`: the contract for what the CLI does, written only in terms of
what a user can observe. The black-box tests enforce it.

### Store

Where the list is saved: the JSON file named by `TODO_FILE`, default
`./.todo.json`. A missing file means an empty list.

### Text

What a todo says. It must not be empty or only whitespace.

### Todo

One task in the list: an id, a text and whether it is done.
