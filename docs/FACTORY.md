# The factory

This repo is a small software factory: a system that turns GitHub issues into released versions of the `todo` CLI (command-line tool) in `app/`. Humans still approve every plan and every merge, so it is a "light" factory rather than a fully automated "dark" one.

It was built as a walking skeleton. The whole pipeline existed first with a human doing every job, and then the jobs were handed to agents (language models run with tools) one at a time.

Terms used here are defined in the [glossary](glossary.md).

## How work flows

An issue moves through eight stations, and a GitHub label starting with `factory:` records which one it is at.

A station is one job in the pipeline, done by a human, an agent or a script. The diagram below shows each station, the file that runs it, and the two points where a human must act.

```
 human / agent / monitor
        │  issue (template: problem, behavior, acceptance criteria)
        ▼
 QUEUE    GitHub Issues; state = factory:* label
        ▼
 TRIAGE   stations.yml (approver adds new): agent → triaged | blocked (question)
        ▼
 PLAN     same run: agent plan as issue comment ──► [HUMAN approves] → planned
        ▼
 BUILD    branch + change + PR "Closes #N" → review
        ▼
 GATES    ci.yml required checks: checks (typecheck, architecture, black-box),
          protected-paths (trust roots need `intent-change`)
        ▼
 REVIEW   [HUMAN merges]  (branch protection: PR + green checks)
          merge closes issue ──► done.yml: strip factory:*; completed → factory:done
        ▼
 DEPLOY   release.yml: green main → GitHub Release todo.tar.gz
        ▼
 MONITOR  monitor.yml (daily): black-box suite vs latest release
          failure → issue factory:new + source:monitor ──► QUEUE
```

In words, each station does this:

- **Queue.** A person, an agent or the monitor opens an issue from the template. The template asks for the problem, the desired behavior and the acceptance criteria.
- **Triage.** An agent decides whether the issue is clear enough to build. If it is not, the agent posts a question and labels the issue `factory:blocked`.
- **Plan.** In the same run, an agent posts a plan as an issue comment. A human reads it and approves by adding `factory:planned`.
- **Build.** An agent writes the change on a branch and opens a pull request (PR) that says `Closes #N`.
- **Gates.** CI (continuous integration: checks that GitHub runs on every PR) must pass. That means typecheck, architecture rules, the black-box tests and the protected-paths rule.
- **Review.** A human merges the PR. Merging closes the issue, and `done.yml` replaces its `factory:*` labels with `factory:done`.
- **Deploy.** Every green push to `main` publishes a GitHub Release containing `todo.tar.gz`.
- **Monitor.** Once a day, the black-box tests run against the latest release. A failure opens a new issue, which puts the problem back in the queue.

The monitor is what makes this a loop rather than a line: the factory's output is tested, and failures become new input.

## Where things live

Each part of the factory maps to one or more files. The `.yml` files are GitHub Actions workflows (automation scripts that GitHub runs when an event happens, such as a label change or a push).

| Factory part   | File                                   |
|----------------|----------------------------------------|
| intent         | `app/SPEC.md`, issue template          |
| queue + states | `factory/github.ts` (labels), `factory/lifecycle.ts` (moves, GitHub writes) |
| GitHub setup   | `factory/github.ts`                    |
| oracle         | `tests/blackbox/`                      |
| gates          | `.github/workflows/ci.yml`, `.github/workflows/gates.yml`, `factory/gates/` |
| review gate    | branch protection (`factory/github.ts`) |
| deploy         | `.github/workflows/release.yml`        |
| terminal state | `.github/workflows/done.yml`, which runs `factory/lifecycle.ts close` |
| monitor        | `.github/workflows/monitor.yml`        |
| triage + plan station | `.github/workflows/stations.yml` (job `triage-plan`), `factory/triage-plan.ts` |
| build station  | `.github/workflows/stations.yml` (job `build`), `factory/build-task.ts`, `factory/loop.ts` |
| review agent   | `factory/review.ts` (local only, see stage 5) |
| code owners    | `.github/CODEOWNERS`                   |

## Who does each station

The factory is automated in five steps, A to E. Each column below shows who does each station at that step.

| Station | A: skeleton | B   | C   | D   | E   |
|---------|-------------|-----|-----|-----|-----|
| triage  | human       | human | agent | agent | agent |
| plan    | human       | human | agent + human approve | same | same |
| build   | human       | agent (pi + OpenRouter in Actions) | agent | agent | agent |
| gates   | CI          | CI  | CI  | + arch rules, adversarial review | same |
| review  | human       | human | human | human / auto-merge low risk | same |
| deploy  | auto        | auto | auto | auto | auto |
| monitor | auto        | auto | auto | auto | + factory evals |

pi is an open-source coding agent that runs from the command line. OpenRouter is a service that gives one API for many language models, so the factory can switch models by changing one name.

Step E also means maintaining the factory itself. Every defect that slips past the gates is answered by changing a gate, a prompt or a rule, not only the code.

## GitHub setup

The GitHub settings the factory depends on are written as data at the top of `factory/github.ts`. One script both applies them and checks for drift, so the settings live in the repo instead of only in someone's memory.

```
 factory/github.ts   LABELS, PROTECTION, ACTIONS_POLICY, SECRETS, BOTS
        │
        ├── setup  ──► create/update labels, branch protection,
        │                Actions policy for gates.yml (idempotent)
        └── assert ──► compare GitHub with the declared state; exit 1 on drift,
                       print a fix per problem
```

`setup` is idempotent (safe to run many times; a second run changes nothing). `assert` exits with an error if GitHub differs from the declared state, and prints how to fix each difference.

Some settings cannot be created or read by a script, so the table shows what each command covers.

| Part                      | setup creates it? | assert checks it?           |
|---------------------------|-------------------|-----------------------------|
| labels                    | yes               | yes; also unknown `factory:*` |
| branch protection on main | yes               | yes                         |
| Actions policy (gates.yml may use `pull_request_target`) | yes | yes |
| secrets                   | no (values)       | names only                  |
| GitHub App exists         | no                | yes (bot user)              |
| App permissions, install  | no                | no: user tokens cannot read them; checked by hand |
| CODEOWNERS syntax         | no (file in repo) | yes (GitHub's error API)    |

Run `node factory/github.ts assert` after `setup`, and again after any change to the repo or App settings.

## Trust roots

A trust root is a file that decides how agent work is judged, or what runs with which rights. They need extra protection because an agent that can change one can change the rules for its own work.

For example, a PR could set `"test:blackbox": "echo ok"` in `package.json`. The test command would then print "ok" without running any tests, and both the agent loop and CI would report success.

The trust roots fall into four groups:

| Group                | Paths                                                  |
|----------------------|--------------------------------------------------------|
| what is checked      | `app/SPEC.md`, `tests/blackbox/`                       |
| who checks           | `.github/`, `factory/` (incl. `factory/bench/`)        |
| what the checks run  | `package.json`, `pnpm-lock.yaml`, `tsconfig.json`, `flake.nix`, `flake.lock` |
| what runs on a dev machine | `.envrc` (read by direnv, a tool that loads settings when you enter the folder) |

### One list, two enforcers

The list lives in one place, `.github/CODEOWNERS` (a GitHub file that names who must approve changes to which paths). Two separate checks read it:

- **GitHub** requires a code owner to approve any PR that touches a listed path.
- **The protected-paths gate** (`factory/gates/protected-paths.ts`) reads the list from `main` and fails unless the PR has the `intent-change` label, added by an approver.

```
 .github/CODEOWNERS ──► GitHub: code owner must approve
        │
        └─(main)─► factory/gates/protected-paths.ts: PR needs intent-change, added by an approver
```

### Why a PR cannot weaken its own gate

The gate runs from `main`, never from the PR, so a PR cannot edit the gate that judges it.

This works because `.github/workflows/gates.yml` runs on `pull_request_target`. That GitHub event runs the workflow as it exists on `main` and never checks out the PR's code. The gate's script and the list of protected paths also come from `main`. The PR's changed files, including the old name of any renamed file, come from the GitHub API.

Two more details close common holes:

- `intent-change` counts only if the most recent change to that label was an approver adding it. Approvers are listed in `APPROVERS` in `gates.yml`, so a bot token cannot add the label and have it count.
- The result is posted as a commit status called `protected-paths` on the PR's latest commit. A check run would not work here, because check runs from `pull_request_target` attach to `main` instead of the PR.

### What is still open

A PR can add a new workflow that posts a fake passing `protected-paths` status. The guard against that is code-owner review of `.github/`.

The list supports only two pattern forms, `/file` and `/dir/`. Any other pattern fails the gate on purpose, so a typo cannot silently unprotect a path.

The cost of this design is friction: dependency upgrades and `tsconfig.json` changes also need `intent-change`.

## Architecture rules

Each layer of the app may import only from the layers its rule allows. `factory/gates/architecture.ts` enforces this.

The rule runs in two places: in CI (the `checks` job) and inside the agent loop (`CHECKS` in `factory/loop.ts`). Running it in the loop means the agent sees a violation and fixes it before a PR exists.

| Layer             | May import                  | Why                                   |
|-------------------|-----------------------------|---------------------------------------|
| `app/src/domain/` | `app/src/domain/`           | pure rules: no I/O, no infra, no CLI  |
| `app/src/infra/`  | `app/src/domain/`, `node:*` | persists domain types; does not know the CLI |
| `tests/blackbox/` | `node:*`                    | spawn the CLI; never import app code  |
| `app/src/cli.ts`  | anything                    | composition + I/O edge                |

Imports are found with TypeScript's `preProcessFile`, which detects `import`, `export ... from`, `import()` and `require`.

One gap remains: the rule cannot see globals such as `process`, `fetch` or `console`. Domain code could use them without importing anything.

## Agent identity (GitHub App)

Agents never use a human's token. Each automated station acts as a GitHub App, which is a separate identity (shown as `<name>[bot]`) that lives under the owner's account without needing a second GitHub account.

The human's token stays on their own machine. The agent job gets a short-lived token instead:

```
 human (primalivet)                 agent job (Actions runner)
 token only on own machine          secrets: BUILD_BOT_APP_ID, BUILD_BOT_PRIVATE_KEY
 approves PRs, adds labels               │ mint token at job start
                                         ▼
                                    1-hour token: this repo only, App's permissions
                                         ▼
                                    push branch, open PR → author swfactory-build[bot]
```

The main reason is review. GitHub does not let anyone approve their own PR. Because the bot is the PR's author, the human can be a required reviewer (backlog item 1, option B).

Three alternatives were considered and rejected:

| Option                         | Problem                                            |
|--------------------------------|----------------------------------------------------|
| Actions `GITHUB_TOKEN`         | PRs it opens do not trigger workflows: no gates    |
| fine-grained token of a human  | still the human; no separation                     |
| second GitHub account          | extra account to own and secure                    |

### `swfactory-build` settings (login `swfactory-build[bot]`)

The build App gets only the permissions it needs to push a branch and open a PR.

| Field                              | Value                                   |
|------------------------------------|-----------------------------------------|
| Homepage URL                       | `https://github.com/primalivet/swfactory` |
| Callback URL, OAuth, Device Flow   | empty / off (the App never acts as a user) |
| Setup URL                          | empty                                   |
| Webhook → Active                   | off (Actions triggers the work)         |
| Contents                           | Read and write (push branch)            |
| Pull requests                      | Read and write (open PR)                |
| Issues                             | Read-only (read plan comment)           |
| Metadata                           | Read-only (mandatory)                   |
| Workflows                          | **No access**                           |
| all other permissions              | No access                               |
| Events                             | none                                    |
| Installable on                     | only this account; installed on `swfactory` only |

Three of these settings matter most:

- **Workflows: No access.** GitHub rejects any push from the App that touches `.github/workflows/`, so the bot cannot edit the gates' workflow files. It can still edit `factory/gates/*.ts`, which is why CODEOWNERS must cover that folder.
- **Issues: Read-only.** The `factory:*` labels are moved by the workflow's own `GITHUB_TOKEN`, not by the bot.
- **Pull requests: write (unconfirmed risk).** This permission may let the bot label its own PR, including with `intent-change`. Do not rely on the label alone (backlog item 1, option C).

### `swfactory-triage-plan` (login `swfactory-triage-plan[bot]`)

The triage-and-plan App has the same settings as `swfactory-build`, except for permissions. It gets Issues **Read and write** (to comment and move labels), Metadata Read-only, and No access to everything else.

`APPS` in `factory/github.ts` declares both Apps, and `assert` prints what to verify by hand.

Labels set with an App token start workflows, unlike labels set with `GITHUB_TOKEN`. Even so, the bot cannot start a build by adding `factory:planned`, because the build job requires that an approver added it.

Both stations live in one workflow, `stations.yml`. Each label change starts one run, and any job whose label does not match is skipped.

### Credentials

Each App needs an ID and a private key stored as repo secrets. The model provider needs one API key.

| Credential      | Used? | Where                                     |
|-----------------|-------|-------------------------------------------|
| App ID          | yes   | repo secrets `BUILD_BOT_APP_ID`, `TRIAGE_PLAN_BOT_APP_ID` |
| private key     | yes   | repo secrets `BUILD_BOT_PRIVATE_KEY`, `TRIAGE_PLAN_BOT_PRIVATE_KEY` (full `.pem` content) |
| client secret   | no    | OAuth only; GitHub requires one to exist; never stored |
| OpenRouter key  | yes   | repo secret `OPENROUTER_API_KEY`           |

Generate the private key under Credentials, then **Key pairs**. Do not use "Client secrets", which is for OAuth. Delete the downloaded `.pem` file once it is stored as a secret.

To rotate a key, generate a new one, update the secret, and then delete the old key on the App page.

## Build station

The build station turns an approved plan into a PR. It runs as the `build` job in `.github/workflows/stations.yml` and starts when an approver labels an issue `factory:planned`.

Label moves, the secret scan and opening the PR are all subcommands of `factory/lifecycle.ts`. The steps, in order:

```
 sender in APPROVERS? ── no ──► fail → factory:blocked
   ▼ yes
 GITHUB_TOKEN: planned → building
 factory/build-task.ts: issue body (only if an approver wrote it) + approved plan:
   latest **Plan** comment by an approver or swfactory-triage-plan[bot],
   last edited before an approver added factory:planned
 pnpm install, pi (pinned) ─► preflight checks
 delete factory/bench/ (hidden tests; restored before the commit)
 factory/loop.ts: pi + MODEL, tools read/edit/write, max 3 iterations ── red ──► factory:blocked
 secret scan: diff must not contain OPENROUTER_API_KEY
 upload runs/ as artifact
 App token minted ─► commit as swfactory-build[bot] ─► push issue-N ─► PR "Closes #N"
 GITHUB_TOKEN: building → review
```

Two steps need a word of explanation. Preflight runs the checks on the untouched code first, so a broken environment stops the run before the agent is blamed for it. `factory/bench/` holds hidden tests, and deleting it keeps the agent from reading them.

Each safety choice in the build station blocks one specific attack:

| Choice | Against |
|--------|---------|
| only approvers can start a build | anyone labelling on a public repo |
| only approver-written text reaches the agent | prompt injection via issue body or comments |
| `GH_TOKEN` only in the steps that need it | agent reading the token from its environment |
| App token minted after the agent finished | agent using the bot's push rights |
| secret scan of the diff | agent writing `OPENROUTER_API_KEY` into a file, then into a public PR |
| App has no `Workflows` permission | agent editing `.github/workflows/` (GitHub rejects the push) |
| CODEOWNERS + 1 required approval | bot changes to trust roots merging without the owner |

Prompt injection means hiding instructions in text the agent reads, such as an issue comment, to make it do something else.

One risk is not covered yet. The agent can still read `OPENROUTER_API_KEY` from its environment and use it. The damage is capped by the key's OpenRouter credit limit of $15 per week.

## Triage + plan station

The triage-and-plan station decides whether an issue is ready to build and, if it is, writes the plan. It runs as the `triage-plan` job in `.github/workflows/stations.yml`.

It starts when an approver labels an issue `factory:new`. An approver who opens an issue from the template adds that label automatically. Comments and label moves are the `factory/lifecycle.ts` subcommands `post-triage` and `fail`.

```
 sender in APPROVERS? ── no ──► skip (issue waits for an approver)
   ▼ yes
 delete factory/bench/ (hidden tests)
 factory/triage-plan.ts fetch (GITHUB_TOKEN): issue + approvers' comments ─► issue.json
 triage agent: pi, tools read/grep/find/ls ─► JSON {decision, reason, question}
   ├─ blocked ─► bot: **Question** comment, new → blocked
   └─ triaged ─► plan agent (same tools) ─► Markdown, checked: has a "Changes" line, no oracle path
                 bot: **Plan** comment, new → triaged
 failure ─► new → blocked + comment with run link
 [HUMAN reads plan, adds factory:planned] ──► build station
```

The plan is checked before it is posted. It must contain a "Changes" line and must not mention any oracle path (the hidden tests the agent may not see).

Each safety choice blocks one specific risk:

| Choice | Against |
|--------|---------|
| only approvers start it | spend and untrusted issue text from anyone |
| read-only tools, no shell | agent changing files or using tokens |
| agent never has a GitHub token; `fetch` runs before, App token after | agent acting on GitHub |
| issue text wrapped as data; only approvers' comments included | prompt injection via issue or comments |
| `factory/bench/` deleted; plan rejected if it names it | plan pointing the build agent at the oracle |
| build uses only a plan edited before approval | plan changed after the human read it |

### Answering a blocked issue

To unblock an issue, an approver answers the question in a comment and then adds `factory:new` again.

The issue's author can also answer, but the agent sees that answer only if the author is an approver. This is the same rule that keeps untrusted text away from the agent.

## Runbook: manual stations (step A)

At step A, a human does every station by hand. Each step below doubles as the spec for the agent that later takes over.

1. **Triage** an issue labelled `factory:new`. Check two things: are the acceptance criteria black-box and testable, and are they in scope of `SPEC.md`?
   - If yes, swap the label to `factory:triaged`.
   - If no, comment with a question and label it `factory:blocked`.
2. **Plan.** Comment on the issue with the files to touch, the risks, and whether `SPEC.md` or the tests must change. If they must, the PR will need `intent-change`. Label the issue `factory:planned`.
3. **Build.** Run `git switch -c issue-N`, implement the change, open a PR with `Closes #N`, and label the issue `factory:review`.
4. **Gates** run automatically. If they are red, fix the branch.
5. **Review.** Read the diff against the plan, then merge.
6. **Deploy** happens on merge. Check the Releases page.
7. **Monitor.** To run it on demand, go to Actions, choose monitor, and click Run workflow.
8. **Close without building** when an issue is abandoned, a duplicate, or won't be done. Close it as "not planned" so `done.yml` does not add `factory:done`, because `factory:done` means something was built.
   ```
   gh issue close N --reason "not planned"
   ```

## Review backlog

These are gaps found while running the factory. Revisit them after the full set of examples is done.

1. **Gates could rewrite themselves.** Solved with three measures, described under Trust roots. The gate runs from `main` via `pull_request_target` (A). `.github/CODEOWNERS` requires code-owner review (B). `intent-change` counts only when an approver adds it (C).

   Still open: a PR can add a workflow that posts a fake passing `protected-paths` status, guarded only by code-owner review. The label also stays valid after later pushes, and `enforce_admins` is off. Option D, a review agent for trust-root changes, is part of step D2.
2. **No terminal state.** Solved. `done.yml` removes the `factory:*` labels when an issue closes, and adds `factory:done` if it closed as completed. Issues closed before this existed (#1, #3, #5) keep their old labels.
3. **PR author was the human's token.** Solved for bot PRs: `swfactory-build[bot]` opens them and the owner approves. The owner's own PRs (factory changes) still merge through an admin bypass, with no review.
4. **`intent-change` is needed on every behavior change.** Any fix that adds a black-box test needs it, so the label risks becoming a rubber stamp. A better rule would tell apart two cases: adding tests from approved acceptance criteria, and changing the existing spec or tests.
5. **The monitor re-runs CI's tests.** That catches drift in packaging and release files only, not real-world problems. It is enough for a CLI, but a service would need probes against the running system.
6. **A release is made on every green push to `main`**, including changes that only touch docs.
7. **The trust-root list was incomplete.** Solved: `.envrc`, `package.json`, `pnpm-lock.yaml`, `tsconfig.json`, `flake.nix` and `flake.lock` were added, and the list now lives in one place, `.github/CODEOWNERS`.
8. **The build station missed its first run.** Issue #5 got `factory:planned` 36 seconds before PR #6 merged `build.yml`. GitHub runs issue-event workflows from `main`, so nothing ran. A workflow is only live after it is merged.
9. **There was no glossary.** One concept had several names: trust root, protected path, intent/oracle paths, `intent-change` files. Solved: [`glossary.md`](glossary.md) defines each term once (station, gate, oracle, hidden test, trust root, plan, approver and so on). Use only those names in docs, code and labels.
10. **There is no route for factory changes.** Most findings from running the factory are changes to workflows, gates or docs (#19, #20, #22). Triage blocks them because they are not product behavior, and the build bot cannot push to `.github/workflows/`. Today they are built by hand. Step E needs a route for them, with the owner as reviewer.
11. **Plan detail does not match change size.** For small features the plan agent writes the full code, so the human reviews the code twice. Revisit this when changes grow.

## Stage notes

Each stage note records what was added, what was measured, and what was left open.

- [`stages/00-target-and-oracle.md`](stages/00-target-and-oracle.md): the product and its black-box tests
- [`stages/01-the-loop.md`](stages/01-the-loop.md): the first bare agent loop and what it got wrong
- [`stages/02-benchmark.md`](stages/02-benchmark.md): comparing models with a hidden test
- [`stages/03-build-station.md`](stages/03-build-station.md): the first end-to-end run of the build station
- [`stages/04-triage-plan.md`](stages/04-triage-plan.md): the triage-and-plan station on one clear and one vague issue
- [`stages/05-review-agent.md`](stages/05-review-agent.md): the review agent (step D2) measured on three merged PRs
