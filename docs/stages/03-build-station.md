# Stage 3: first run of the build station

The build station took one issue from plan to merged pull request (PR), and the result passed all 8 hidden tests. The run also exposed a hole: the hidden test sat in the agent's checkout, where it could have read it.

This is step B in practice. A human writes the issue and the plan, the agent builds the change in GitHub Actions (GitHub's built-in automation), and the human reviews it.

## Timeline

The diagram shows who did what, minute by minute.

```
 08:35  human: issue #8 (template sections), factory:new → factory:triaged
        human: **Plan** comment (4 files, id-reuse test must fail if rm does nothing)
 08:41  human: factory:triaged → factory:planned
        build.yml ─► factory:building ─► task from issue + plan ─► preflight green
        loop.ts: glm-5.3-flash, 1 iteration, 7 turns, checks green   (42 s)
        App token ─► push issue-8 ─► PR #9 by swfactory-build[bot] ─► factory:review
 08:42  ci.yml on the bot PR: checks green, protected-paths red (no intent-change)
 08:47  human: + intent-change ─► protected-paths green
        human: approve (allowed: bot is the author) ─► merge ─► release green
        hidden test (factory/bench/rm, 8 cases) on main: 8/8
 09:11  human: remove factory:review from the closed issue by hand
```

In words:

1. At 08:35 a human opened issue #8, triaged it, and posted a plan. The plan named 4 files and said the id-reuse test must fail if `rm` does nothing.
2. At 08:41 the human approved the plan with `factory:planned`. The build station built the task, preflight passed, and the agent finished in one iteration in 42 seconds. The bot pushed a branch and opened PR #9.
3. At 08:42 CI (the checks GitHub runs on every PR) passed, but the protected-paths gate failed because the PR changed the spec and tests without `intent-change`.
4. At 08:47 the human added `intent-change`, approved and merged. The release built, and the hidden test passed 8/8 on `main`.
5. At 09:11 the human removed a leftover `factory:review` label by hand.

## Run numbers

| Metric           | Value                                 |
|------------------|---------------------------------------|
| model            | `z-ai/glm-5.3-flash`, pi 1.4.0        |
| iterations/turns | 1 / 7                                 |
| tokens           | 7,208 in, 26,957 cache read, 2,643 out |
| cost             | $0.0032 (bench: $0.0007)              |
| build job        | 1 m 28 s (agent 42 s)                 |
| files changed    | the 4 the plan named, nothing else    |
| hidden test      | 8/8                                   |

The cost was about 4.6 times the benchmark run for the same task. The task text was different, though: an issue plus a plan instead of `task.md`. With only one run, do not read more into it.

## What worked

- **Bot PRs start workflows.** `ci.yml` ran on PR #9. A PR opened with Actions' own `GITHUB_TOKEN` would not have started it, which is why the factory uses a GitHub App.
- **Protected paths caught the bot.** The plan changed `app/SPEC.md` and `tests/blackbox/`, and the gate stayed red until a human added `intent-change`.
- **The owner could review bot PRs.** The approval counted, because the PR's author was `swfactory-build[bot]` and not the owner.
- **The agent followed the plan.** It wrote the same production code as the benchmark runs: `remove()` mirrors `complete()`, and `rm` reuses `parseId`.

The id-reuse test was the strong version the plan asked for. It adds `a`, removes item 1, adds `b`, and expects `added 2`, so it fails if `rm` does nothing.

In the benchmark, deepseek wrote the weak version, which removed item 2 after two adds. Naming that failure mode in the plan was enough to avoid it here.

## What went wrong

| Finding | Effect | Answer |
|---------|--------|--------|
| First `factory:planned` (issue #5) came 36 s before `build.yml` merged | no run; `issues` events run workflows from `main` | a workflow is live only after merge (backlog 8) |
| `factory/bench/` was in the agent's checkout | agent could read the hidden test and `task.md`. Log: it did not | `build.yml` deletes it before the loop, restores it before the commit (PR #10) |
| first plan comment named the hidden test's path | pointed the agent at the oracle | removed before the build started. Plans must not name the oracle |
| agent had no way to run checks | tried an empty `edit` on `package.json`, then "verified by review" | none yet. Same as stage 1 lesson 4 |
| issue #8 closed with `factory:review` | queue shows a finished item as in review | removed by hand; backlog 2 still open |
| owner PRs (#7, #10) cannot be approved | required review blocks them | merge with `gh pr merge --admin` (`enforce_admins: false`) |

## Checking the run

The run's logs show the agent never opened the hidden test. Here is how to check that for any run.

The `runs-issue-N` artifact (a file bundle saved by the workflow) holds pi's JSON events. These commands download it and list every file the agent read, edited or wrote:

```
gh run download <run-id> -n runs-issue-N -D <dir>
grep -ho '"name":"\(read\|edit\|write\)","arguments":{[^}]*"path":"[^"]*"' <dir>/*/iter-*.jsonl | sort | uniq -c
```

In run 42189451976, the agent read and edited only files in `app/`, `tests/blackbox/` and `package.json` (the empty edit). It never touched `factory/bench/`.

## Lessons

1. **A hidden test is only hidden if the harness hides it.** The benchmark hid it, and the build station did not. Every place that runs an agent needs the same isolation, and copies of that isolation logic drift apart.
2. **The plan is part of the agent's input.** It reaches the agent word for word, so it must not name the oracle. Whoever writes the plan, a human now and an agent at step C, needs this rule.
3. **A precise plan matters more than the choice of model.** The plan named the weak-test trap, and the agent avoided it.
4. **Owner PRs and bot PRs take different review paths.** For a bot PR, the owner approves. For an owner PR, an admin bypass merges it with no second reviewer. The owner PRs are the factory changes, which touch the trust roots, so the riskiest changes get the least review.
