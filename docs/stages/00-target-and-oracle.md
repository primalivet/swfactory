# Stage 0: target product and outer oracle

Before any agent touches code, the factory needs two things: something to build, and a way to know it still works without reading the code changes.

1. The thing to build is `app/`, a small `todo` CLI (command-line tool).
2. The way to know it works is `tests/blackbox/`, the oracle (the tests that decide whether the product meets its spec, and that the agent may not change).

```
            intent                         oracle
  app/SPEC.md ──────► [ factory ] ──────► tests/blackbox/
  (what it should do)  (stages 1-7)       (does it still do it?)
```

`app/SPEC.md` holds the intent: what the CLI should do, written only in terms a user can observe. The black-box tests check that intent from the outside.

## Why black-box tests come first

A black-box test runs the program the way a user would and checks only what comes out. It never looks at the code inside.

Two sources argue for starting here. Jacob (Syntax podcast, episode 1049) says the first thing to build on the way to a factory is a black-box suite, because it makes refactoring safe, and that makes building the factory safe. Addy Osmani says a loop only earns autonomy when its check is cheap, fast and hard to fake.

The black-box tests here follow three rules:

- They start the CLI as a separate process, as a user would, and never import anything from `app/`.
- They check only stdout, stderr and the exit code, and only against `SPEC.md`.
- Each test gets its own `TODO_FILE` in a temporary folder, so tests cannot affect each other and can run in parallel.

Because the tests never see the code inside, an agent cannot pass them by bending that code. It has to make the product behave correctly.

These tests are the lights that stay on even in a dark factory, where no human reads the code.

## Layout chosen for later gates

The code is split into three layers now, so that a later gate can enforce the boundaries between them.

```
app/src/
  domain/todo.ts       pure rules, no I/O       ◄── stage 4: arch test forbids
  infra/file-store.ts  JSON file persistence         domain → infra/node:fs
  cli.ts               composition + I/O edge
```

- `domain/` holds the rules, with no file or screen access (I/O).
- `infra/` saves and loads the list as a JSON file.
- `cli.ts` wires the two together and handles input and output.

A later architecture test will stop `domain/` from importing `infra/` or `node:fs`.

The product is incomplete on purpose. It has no `rm` and no `edit`, and `done abc` prints `no todo with id NaN`. Those gaps become the first items in the queue.

## Run

These commands set up the tools, install packages, and run both checks. Nix (a tool that installs exact versions of the toolchain) or direnv (which loads that setup when you enter the folder) provides the environment.

```
nix develop        # or: direnv allow
pnpm install
pnpm typecheck
pnpm test:blackbox
pnpm todo add hello
```

## Gates available after stage 0

A gate is a check a change must pass before it moves on. Two exist at this point:

| Gate            | Cost  | Fakeable by agent?                  |
|-----------------|-------|-------------------------------------|
| `tsc --noEmit`  | ~1s   | hard (needs casts; ban them later)  |
| black-box tests | ~1s   | only by editing tests → protect them|

`tsc --noEmit` is the TypeScript typecheck. An agent could only fake it with type casts (code that tells the compiler to trust a type), which a later rule can ban.

## Open question carried to stage 2

The agent can still edit `tests/blackbox/`, which means it could make the oracle agree with its code.

There are two ways to close this. The harness (the walls around the agent's loop) can make the folder read-only, or a gate can reject any change that touches it.
