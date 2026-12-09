# Stage 4: triage + plan station (step C)

The triage-and-plan agent made the right call on both test issues. It planned and built the clear one for about $0.011 in model cost, and it asked a sharp question about the vague one instead of guessing.

This is step C in practice. The agent triages (decides whether an issue is clear enough to build) and plans, a human approves the plan, and the build station builds it. We tried it on two issues: #16, a clear request, and #17, a vague one.

## Timeline

```
 #16 todo edit (clear)
 12:10  human: factory:new
 12:11  bot: **Plan** comment, new → triaged                   (64 s)
 12:17  human: factory:planned
 12:18  build: PR #18 by swfactory-build[bot], 1 iteration, checks green
 12:19  protected-paths red → human: intent-change → green → approve → merge
 12:27  closed → done.yml: factory:done

 #17 "make todo list easier to read" (vague)
 12:28  human: factory:new
 12:28  bot: **Question** comment, new → blocked              (38 s)
 12:33  human: closed → done.yml: factory:done
```

Issue #16 asked for `todo edit`. The bot posted a plan in 64 seconds, a human approved it, and the build station opened PR #18, which passed the checks in one iteration. The protected-paths gate failed until the human added `intent-change`, and then the human approved and merged.

Issue #17 asked to "make todo list easier to read". The bot posted a question in 38 seconds and labelled the issue `factory:blocked`. The human then closed it.

## Run numbers

All runs used `z-ai/glm-5.3-flash` with pi 1.4.0 (pi is an open-source coding agent).

| Run          | Turns | Tokens in | Cache read | Tokens out | $      |
|--------------|-------|-----------|------------|------------|--------|
| #16 triage   | 3     | 5,014     | 1,728      | 308        | 0.0010 |
| #16 plan     | 7     | 15,816    | 5,376      | 1,538      | 0.0033 |
| #16 build    | 11    | –         | –          | –          | 0.0070 |
| #17 triage   | 2     | 3,318     | 320        | 200        | 0.0006 |

Taking one feature from issue to merged PR cost about $0.011 in model use.

## What worked

- **Triage was right both times.** The question on #17 was concrete. `app/SPEC.md` fixes the format of each `list` line, so "easier to read" contradicts the spec until someone says what the lines should look like.
- **Each station had its own identity.** Comments and label moves showed as `swfactory-triage-plan[bot]`, and the build showed as `swfactory-build[bot]`.
- **The agents never saw the oracle.** They read only `app/`, `tests/blackbox/` and `.github/CODEOWNERS`. `factory/bench/`, which holds the hidden tests, was deleted before both stations ran.
- **The plan went beyond the issue.** It named traps and added tests for them: editing by id after an `rm`, and keeping the done state. The build changed exactly the 4 files the plan named.
- **All 6 acceptance criteria hold on `main`.** We checked them by hand, because there is no hidden test for `edit`.

### A plan edited after approval is refused

The build only accepts a plan that was last edited before a human approved it. We tested this on #16 after it was closed:

```
approval (factory:planned)     12:17:29Z
plan comment updated_at        12:11:18Z  ≤ approval → build-task accepts
owner edits one character      later      > approval → build-task fails:
  "no **Plan** comment edited before approval at 2026-11-06T12:17:29Z"
```

The plan was last edited at 12:11:18, before the 12:17:29 approval, so `build-task` accepted it. After the owner changed one character, the edit time was later than the approval, and `build-task` refused it.

## Findings

| Finding | Effect | Issue |
|---------|--------|-------|
| `build.yml` removes only `factory:planned` | #16 had `triaged` + `building`/`review` at once | #19 |
| #17 closed with the default reason | `factory:done` on an issue nothing was built for | #20 |
| plan-agent test "failed edit leaves file unchanged" runs on an empty list | it can never fail | #21 |
| every label the bot sets starts `triage-plan` and `build`, both skipped | noise in the Actions list | #22 |
| the plan contains the full code | the plan agent does most of the build; the human reviews the code twice | open |
| #19, #20, #22 change workflows or docs | the factory cannot build them: triage blocks non-product work, the build bot cannot push workflows | backlog 10 |

## Lessons

1. **An approval must point at text, not only at a label.** A label says "approved" but not *what* was approved. Comparing the plan's edit time with the label's time ties the approval to the exact plan the human read.
2. **Agent-written tests still need an outside check.** This repeats stage 2. The plan agent named the "saves before validating" trap, but the test it wrote for that trap cannot fail. With no hidden test for `edit`, only reading the code caught it.
3. **The factory builds the product, not itself.** Most findings from running the factory are changes to the factory, and they have no route through it yet. Step E adds that route.
4. **How detailed a plan should be depends on the size of the change.** For a small feature, a plan that includes the code is cheap to review. Revisit this when changes grow.
