# Stage 5: review agent, measured on old PRs (step D2)

The review agent flagged the known bad PR every time and found two real test gaps nobody had known about. It also raised one false alarm in nine runs.

The goal of step D2 is a second agent that finds what a human reviewer would otherwise have to find. Before trusting it on new pull requests (PRs), we ran it on merged PRs where we already knew the answer.

## How it runs

The reviewer gets the same task text the build agent got, reads the PR's code, and returns a verdict with a list of findings.

```
 node factory/review.ts <pr> <model> <run-dir> [task-file]
   task: factory/build-task.ts for the issue the PR closes (same text the build agent got)
   git worktree at the PR head, factory/bench/ deleted
   pi, tools read/grep/find/ls ─► JSON {verdict, findings[{severity, file, problem, example}]}
   verdict "fail" ⇔ any finding is "high"
```

In words:

1. `factory/build-task.ts` rebuilds the task from the issue the PR closes.
2. A git worktree (a separate checkout of the repo) is made at the PR's latest commit, and `factory/bench/`, which holds the hidden tests, is deleted.
3. pi (an open-source coding agent) reviews the code using only read-only tools.
4. It returns JSON with a verdict and findings. Each finding has a severity, a file, a problem and an example.

The verdict is "fail" if and only if at least one finding is rated "high".

## Test set

We picked three merged PRs with known answers: one with a real defect and two without.

| PR  | Change            | Known                                                  | Want |
|-----|-------------------|--------------------------------------------------------|------|
| #18 | `todo edit`       | "failed edit leaves the file unchanged" runs on an empty list (fixed later by #21) | fail |
| #27 | test fix for #18  | nothing                                                | pass |
| #9  | `todo rm`         | nothing                                                | pass |

One PR needed a workaround. The plan comment on issue #16, which PR #18 closed, was edited after approval when we tested that rule in stage 4, so `build-task.ts` now refuses it.

For the #18 runs we rebuilt the task file from the original comment, which GitHub keeps in its edit history. The only edit had been one period.

## Results

We used `z-ai/glm-5.3-flash` with pi 1.4.0, three runs per PR.

| PR  | Verdicts           | Turns | $ per run      |
|-----|--------------------|-------|----------------|
| #18 | fail, fail, fail   | 1–3   | 0.0004–0.0012  |
| #27 | pass, pass, pass   | 2     | 0.0002         |
| #9  | pass, fail, pass   | 1–3   | 0.0001–0.0016  |

All findings on #18 were real, and every run found at least one of them:

- "failed edit leaves the file unchanged" runs on an empty list. This was the known defect.
- The "edit without text" error test also runs on an empty list. A CLI that saves the empty text before validating it would pass the whole suite.
- "edit targets the item by id, others untouched" runs `rm 1` first. That leaves only one item, so no other item is actually checked.

The second and third findings were new to us. PR #21 had fixed the first two by accident, because its tests run on a list with one item.

The one wrong "fail" was run 2 on #9. It reported that a `remove` that does nothing on a one-item list would pass the whole suite.

That is true, and the plan did ask for tests that fail if `rm` does nothing. But nobody would write that particular bug, so we count it as noise.

## What changed while measuring

The prompt and parser were fixed three times during the runs:

| Problem | Fix in the prompt or parser |
|---|---|
| Run 1: #18's known defect found, rated "low", verdict pass | "high" now includes "a test that cannot catch the bug it was written for" and "a criterion with no test" |
| #9: "test X passes with a no-op `rm`", but test Y catches it | the wrong implementation must pass every test in `tests/blackbox/`; check the others before reporting |
| 2 of 9 replies had text around the JSON | parse from the first `{` to the last `}` |

A no-op `rm` is one that does nothing. The second fix matters most: a finding only counts if the wrong code would pass the whole suite, not one test.

## Limits

Three PRs and nine runs are enough to see the reviewer work, but not to measure how often it is right.

The reviewer has read-only tools, so it cannot run a wrong implementation against the tests. A claim like "passes every test" is the model's reading of the code, not a test result.

The next step closes that gap. The reviewer writes the wrong implementation as a patch, and the factory applies it and runs the suite. Only a patch that still passes every test counts as a confirmed finding.

The reviewer is not wired into CI (the checks GitHub runs on every PR) yet. The open questions are listed in the PR that added it.
