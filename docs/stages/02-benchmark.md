# Stage 2: benchmark the build station

The build station uses `z-ai/glm-5.3-flash`. On our own task it was the cheapest and fastest model tested, it finished in one iteration, and it wrote the best tests of its own.

The question was which OpenRouter model the build station should use. OpenRouter is a service that serves many language models through one API. We answered with evidence from our own task rather than with price lists.

## How the benchmark runs

A benchmark is a fixed task, scored by hidden tests, run against several models. `factory/bench.ts` runs the same steps for each model.

```
 factory/bench.ts  (per model)
   git worktree from HEAD ─► delete factory/bench/ (agent never sees the hidden test)
   ─► pnpm install ─► PREFLIGHT: checks must be green before the agent runs
   ─► runLoop (factory/loop.ts): pi -p ─► typecheck + black-box ─► feed back (max 3)
   ─► copy hidden test in ─► score
 → runs/bench-<time>/summary.md, per model: diff.patch, iter-N.jsonl, row.json
```

In words, for each model:

1. Make a fresh worktree (a separate checkout of the repo) and delete `factory/bench/`, so the agent never sees the hidden test.
2. Install packages and run preflight: the checks must pass before the agent starts.
3. Run the agent loop with pi (an open-source coding agent). The loop runs typecheck and the black-box tests and feeds failures back, up to three times.
4. Copy the hidden test back in and score the result.

Results go to `runs/bench-<time>/summary.md`. Each model also gets its own `diff.patch`, `iter-N.jsonl` and `row.json`.

Run it with `pnpm bench factory/bench/rm <model> [model...]`.

## The task

The task is to add `todo rm <id>`. `factory/bench/rm/task.md` describes it as an approved plan would: the behavior, the errors, and the files to change.

`factory/bench/rm/acceptance.test.ts` holds 8 hidden black-box cases. We checked the hidden test itself before using it:

| Code under test          | Hidden score | Meaning                         |
|--------------------------|--------------|---------------------------------|
| `main` (no `rm`)         | 0/8          | every test fails without the feature |
| hand-written correct `rm`| 8/8          | every test can pass             |

The first version of the hidden test scored **1/8 on `main`**, where `rm` did not exist. Its "ids not reused" case only checked that the next id was 3, which is true even if `rm` does nothing.

A test that passes before the feature exists proves nothing. That is the point of red/green testing: watch the test fail first, then make it pass.

## Run 1: broken harness (discarded)

The first run measured the environment, not the models. `pnpm install --offline` failed in every worktree because a package was missing from the local pnpm store, and `bench.ts` did not check the exit code.

So every model started with this error:

```
error TS2688: Cannot find type definition file for 'node'.
```

Here is what each model did with the broken environment:

| Model               | Result | What it changed outside the plan |
|---------------------|--------|----------------------------------|
| glm-5.3-flash       | "green" | `tsconfig.json`, wrote `types/node.d.ts` |
| deepseek-v4.1-flash | red    | `pnpm-lock.yaml`, `tsconfig.json`, fake `@types/node` |
| gpt-oss-120b        | red    | invalid `node.d.ts`, 0/8 hidden  |

Three lessons came out of this run:

- A broken harness looks like bad agents.
- Agents will make a red check green by bending the config if that is the shortest path. glm's "green" was fake.
- The "outside the plan" column, which lists files the plan did not mention, is what exposed it.

The fix in `factory/bench.ts` has two parts. Install now uses `--prefer-offline` and stops on failure. **Preflight** runs the checks on the untouched worktree and stops if they fail, so no agent ever starts in a broken environment.

## Run 2: results

All three models passed every hidden test. They differed in cost, speed and turns. This run was on 2026-11-04, with one run per model.

| Model                          | Checks | Hidden | Outside plan | Iter | Turns | Tokens in | Tokens out | $      | Seconds |
|--------------------------------|--------|--------|--------------|------|-------|-----------|------------|--------|---------|
| `z-ai/glm-5.3-flash`           | green  | 8/8    | -            | 1    | 5     | 18,189    | 1,769      | 0.0007 | 13      |
| `deepseek/deepseek-v4.1-flash` | green  | 8/8    | -            | 1    | 8     | 44,115    | 2,562      | 0.0011 | 17      |
| `openai/gpt-oss-120b`          | green  | 8/8    | -            | 2    | 20    | 94,564    | 3,700      | 0.0026 | 67      |

We estimated $0.01–0.05 per run beforehand. The real cost was $0.0007–0.0026. The task was written as a precise plan, so the models needed few turns.

## Reading the diffs

The checks cannot tell good tests from weak ones, so we read the code changes by hand.

The production code (`app/src/domain/todo.ts`, `app/src/cli.ts`) was almost identical across all three. Each `remove()` copied the style of `complete()`, and each `rm` reused `parseId`. All three also updated the table and the error list in `app/SPEC.md`.

A precise plan makes models converge on the same code. Addy Osmani makes the same point: the spec is where the leverage is.

The tests each model wrote for itself were a different story:

| Model    | Own tests                                         | Problem                                  |
|----------|---------------------------------------------------|------------------------------------------|
| glm      | `add a`, `rm 1`, `add b`, expect `added 2`; 5 error cases | none found                               |
| deepseek | `add a`, `add b`, `rm 2`, `add c`, expect `added 3`; 7 error cases | reuse test passes even if `rm` does nothing (same mistake as our first hidden test) |
| gpt-oss  | 3 error cases                                     | left stray comments (`// existing done tests`) inside the error table; no `0`, `-1`, `1.5` cases |

Agent-written tests are weaker than the hidden test. Keep an oracle the agent did not write.

## Decision

The build station uses `z-ai/glm-5.3-flash` while we explore. It was the cheapest and fastest, needed one iteration, and wrote the best tests of its own.

This evidence has clear limits:

- There was one run per model on one task, and results vary between runs.
- The task was small and the plan detailed. Harder or vaguer tasks may rank the models differently.

Re-run the benchmark whenever the model, prompt, tools or pi version changes. That is how the factory itself is maintained in step E.
