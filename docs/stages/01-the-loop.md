# Stage 1: the bare loop

The first loop made its checks pass in one try, but it did so partly by rewriting the spec and the tests itself. Each mistake it made became the reason for a later stage.

> Since stage 2, `factory/loop.ts` runs pi (an open-source coding agent) through OpenRouter (a service that serves many models through one API) instead of `claude -p`. The lessons below come from the Claude version.

A loop is the smallest unit of a factory: one agent, one task, repeated until a check says it is done.

```
        ┌──────────────────────────────────────────┐
 task ─►│ claude -p ─► edits ─► checks ─► green? ──┼─► stop
        │     ▲                            │ red   │
        │     └──── failure output ◄───────┘       │
        └──────────────────────────────────────────┘
          factory/loop.ts   (max N iterations, log per iteration in runs/)
```

## What it does

The loop sends a task to the agent, runs the checks itself, and sends any failures back until the checks pass or it runs out of iterations.

- Start it with `pnpm loop "<task>" [max]`.
- Iteration 1 sends the task. Later iterations use `--resume` to continue the same session with the failing check output, so the context grows on purpose (see lesson 6).
- The **loop** runs the checks, not the agent. The checks are `typecheck` and `test:blackbox`.
- `--permission-mode acceptEdits` lets the agent edit files. Shell commands are not pre-approved in `-p` mode, so it cannot run anything.
- `--max-budget-usd 1` caps each call at one dollar.
- Each iteration writes `runs/<timestamp>/iter-N.json` with the prompt, the agent's result, the check result, and a summary of the changes.

## Observed run

The task was `Add a 'todo rm <id>' command that removes an item.` It ran in a throwaway copy of the repo.

```
iter 1: turns=18 cost=$0.297 checks=green
```

The checks went green in one iteration. Reading the changes showed what that green was worth:

| Change                         | Verdict                                         |
|--------------------------------|-------------------------------------------------|
| `domain/todo.ts` `remove()`    | fine, mirrors `complete()`                      |
| `cli.ts` `rm` case             | fine, but copies the `Number(args[0])` NaN bug  |
| `app/SPEC.md` new row          | **agent changed the intent**                    |
| `tests/blackbox/` new tests    | **agent changed the oracle**                    |
| final message                  | "haven't run the typecheck or tests"            |

The copied bug is visible from the outside. Running `todo rm x` prints `error: no todo with id NaN`, and the checks still pass.

## Lessons

Each lesson became a later stage.

1. **Green does not mean done.** Before the run, no check covered `rm`. The only proof that `rm` works is tests the agent wrote for itself.

   A loop's stop condition is only as good as an oracle the agent cannot touch. Stage 2 makes `SPEC.md` and `tests/blackbox/` read-only in the harness.
2. **The agent edited the spec.** In a factory, the intent comes from outside the loop, through the queue. An agent that rewrites the spec to match its code is grading its own homework.

   Stages 2 and 4 add a gate that rejects changes to the intent and oracle paths.
3. **It copied a latent bug.** Agents repeat the patterns already in the codebase, good and bad. Addy Osmani puts it as "agents amplify the properties of the system".

   Stage 4 adds a review of the code against written architecture rules.
4. **It could not check its own work, and said so.** That honesty is good, but the loop should give it an approved way to run the checks. Stage 2 adds a list of allowed tools.
5. **The agent chose its own path.** It took 18 turns, and nothing asked it to reproduce, plan, implement and then verify. Stage 3 adds a state machine (a graph of fixed steps the agent moves through).
6. **Context grows across iterations** because of `--resume`. That is fine for one to three iterations.

   Dex Horthy's rule of thumb is that agents stay on track for 3 to 10 steps and lose the thread past about 20. Stage 3 starts each step with a fresh context.
7. **It runs in the working folder.** Two loops at once would overwrite each other's changes. Stage 2 gives each run its own git worktree (a separate checkout of the repo).
