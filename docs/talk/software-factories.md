# Software factories

## What is a software factory?
---
visual: big quote, list of bullets
text: keep as is
---

> "You are building the factory that build your softare"
> Addy Osmani

- A system of stations that turns intent into shipped software.
- The term as existed with similar meaning since the 60's.
- The product is the software while the lasting asset is the factory that makes it.

## Loop, harness, factory
---
visual: big quote on top, then big factory circle, with a few smaller harness circle inside, with one smaller loop circle inside. Then bullets below
text: keep as is
---

> "It is not a bigger agent; it is an org chart made of loops"
> Addy Osmani

- Loop: one agent doing one job on repeat until checks says "done".
- Harness: sandbox, tools, memory and definitions of "done".
- Factory: many harnessed loops that is fed from a queue and drained through gates.

## History
---
visual: timeline of events, annotate waves on timeline, make sure it does not overflow
text: keep as is
---

### Timeline: First wave - process, reuse, standard tools and human workers
- 1968: Bob Bemer urges GE to build a "software factory": standards tools and controls.
- 1969: Hitachi opens a "software factory"; Japanese firms follow in the 70s-80s.

### Timeline: Second wave - "lights out"
- 2001: FANUC, Japanese robotics company start running "lights out".
- 2004: Microsoft "Software Factories": models, DSLs and code generation.
- 2026: The word comes back, now with agents as the workers.

## History: 2026
---
visual: big quote on top. Timeline of events, annotate wave on timeline, the timeline starts with 2026 then it includes the months mentioned in the bullets
text: keep as is
---

> generating code is cheap; verifying it is the hard part 
> General theme in discussions

### Timeline: The 2026 wave
- Jan: Dan Shapiro's five levels, from "spicy autocomplete" to the dark factory.
- Feb: StrongDM: "code must not be written by humans; code must not be reviewed by humans"
- Feb: Osmani, "The Factory Model": generation is not the bottleneck, verification is.
- Jul:  Osmani, "Software Factories, Light and Dark"
- Aug: Swamp Club runs as deterministic lights on factory.


## How does a factory work?
---
visual: let's keep an infinite animation that is paused and we can control with arrow keys, the arrow keys control branching as well as light and dark alternative routes. The notes related to each step is visible when a step is active/navigated to. We can play the animation using a play/pause toggle, it then has a sequence of animations for each possible flow. When playing a step is shown for 2 seconds.
text: keep as is but show as messages below animations when it happens.
---

Steps
- Queue: work items with intent and acceptance criteria
- Triage: is the item clear, is it in scope, worth doing?
    - Yes: on to plan
    - Unclear: back to the author with questions
    - No: closed with a reason
- Plan: the agent writes how it will meet the criteria
    - Light: a human approves the plan before build
    - Dark: no stop. The plan goes straight to build
- Build: the agent writes the code and its own tests
- Gates: fixed checks between stations, compiling, linting, types, rules etc.
    - Fail: back to build with the error
- Oracle: tests the agent did not write and cannot see or change
    - Fail: back to build. The tests stay hidden.
- Review: agents read the change from many angles, adversarial, CI, security, agent, code etc.
    - Failed: back to build with review results
    - Approved:
        - Light: merge by a human
        - Dark: automatically merged
- Deploy: changes run and the pipeline is watched
    - Failure: new item in Queue.
- Signals: monitoring, tracing, and analysis feedback are all collected as signals to feed Queue.

Maintenance lies in managing the factory and apply prevention to escaped defects.

## Variants
---
visual: just follow the set theme
text: keep as is
---

- Light factory: humans approve the plan and merge. 
- Dark factory: specs in, software out, humans watch and maintain the system.
- Hybrid by station: each loop has its own switch; never one mode for all.
- Hybrid by risk: auto-merge low-risk changes, humans for risky ones.
- Shape: free loop (model picks the path) vs fixed graph of stations.
- Deterministic first: workflow as code, model calls only for judgment 

## Lights on or off?
---
visual: big quote to the right, bullets on the left
text: keep as is
---

> We can have as much autonomy as we can cheaply and reliably verify, not an inch more
> Addy Osmani

- Lights off factory ships without a human involved in changes. You need to be able to verify them somehow.
- A loop can earn to be in the dark only when verification is cheap, frequent, reliable and hard to fake.
- Darkness require black box testing, digital twin copies of external services etc.
- Lights on is not failure. It put's light where checks are not strong enought, yet.
- In full light on we review both plans AND diffs.

## What does the humans do?
---
visual: big quote to the left, bullets on the right
text: keep as is
---

> Engineers own the outer loop: contraints, sampling, audit, ownershop
> General agreement

- Judgement is still relevant, but relocated.
- Upstream: intent, architecture, quality bars.
- Downstream: evidence, risk, ownership of the merge.
- From humans in the loop to humans around the loops.

## Agents do what's needed goals
---
visual: big quote on top, bullets below
text: keep as is
---

> Agents achieve goals, but paves their way to get there, essentially grading their own homework.
> me :)

Examples of misbehavior
- Agents edit specs, tests to achieve their goals
- Agents edit configuration to make a build green.
- Agents amplify the codebase, copies existing bugs in new code.
- Agents write test's that pass even if features does nothing.

## Oracle: Trust root that guards the guards
---
visual: human face in ascii on top overlooking the bullets below, don't include text in the ascii "image"
text: keep as is
---

- Trust root is usually a file that decides how an agents work is judged. 
- Guards other guards: tests, specs, configuration, gates, lockfiles and development setup.
- Changes to trust roots need explicit human intent.

## The problem of review
---
visual: reading glasses and pen as ascii on top, bullets below, don't include text in the ascii "image"
text: keep as is
---

- Review has worked before since reading was cheaper than writing. This is no longer the case.
- The hard part has moved from writing the code to know if we can trust it.
- Agent reasoning is discarded or not available from providers, so reviewer has to rebuild intent, "why was this done".
- According to Faros AI review time is up ~440%, zero review merged are up ~30%.

## Review from many perspectives
---
visual: big quote on top, bullets below
text: keep as is
---

> A single reviewer will be weak in self-review and it wont cover nearly enough aspects.
> me again

- Multiple reviewers cover different perspectives: code, adversarial, interface, comments, CI security, agent configuration etc.
- Needs to be adapted for the specific codebase and verification systems.
- Always need a fresh context and only the diff.
- Skipped files is failure
- Strict verdicts

## Comprehension debt
---
visual: bullets only
text: keep as is
---

- The gap between the amount of code that exist and how much a human understands.
- Comprehension debt does not give friction like technical debt. Velocity, throughput and stability metrics still look healthy.
- Anthropic study showing that AI-assited engineers scored 17% lower on comprehension test.
- Factories grow comprehension debt by design as fewer humans are involved.
- Fewer or no one can answer to "how does X work?"
- Who carries responsibilities around uptime, reintroduction of bugs, sensitive data, legal requirements etc?
- Technical debt does not disappear, it grows as well.

## More on debt
---
visual: bullets only
text: keep as is
---

- Technical debt lives in code
- Comprehension debt lives in people's head
- Intent debt lives in missing artifacts, the "why" was never written down.
- Agents can not pay intent debt, intent has to come from humans.
- Cognitive surrender: AI's output slowly becomes your output.
- Skill decay: using agents skips the reps that builds judgment.

## What can we do against comprehension debt?
---
visual: bullets only
text: keep as is
---

- Move understanding up: humans own specs, plans and oracle.
- Work with the plan as the review unit
- Write down the why as specs, decision records, AGENTS.md etc.
- Keep small PRs: As the unit of review is the PR it allows for easier understanding.
- Architecture rules: keeps boundaries and domain models. 

## Links
---
visual: grid of links
text: keep as is
---

- [Dan Shapiro: The Five Levels](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)
- [Simon Willison on Dan Shapiro's five levels](https://simonwillison.net/2026/Jan/28/the-five-levels/)
- [Adam Jacob on RedMonk](https://redmonk.com/videos/adam-jacob-ai-maximalist/)
- [Anthropic, How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills)
- [Changelog & Friends #130, Automation at the speed of Swamp](https://podscripts.co/podcasts/the-changelog-software-development-open-source/automation-at-the-speed-of-swamp-friends)
- [Cusumano, Japan's Software Factories (1991)](https://academic.oup.com/book/52424)
- [Cusumano, early software factory history (MIT working paper)](https://dspace.mit.edu/handle/1721.1/48985)
- [Greenfield & Short, Software Factories (SPLC 2004)](https://rd.springer.com/chapter/10.1007/978-3-540-28630-1_19)
- [Osmani, Agentic Autonomy Levels](https://addyosmani.com/blog/agentic-autonomy-levels/)
- [Osmani, Agentic Code Quality](https://addyosmani.com/blog/agentic-code-quality/)
- [Osmani, Agentic Skill Decay](https://addyosmani.com/blog/agentic-skill-decay/)
- [Osmani, Cognitive Surrender](https://addyosmani.com/blog/cognitive-surrender/)
- [Osmani, Comprehension Debt](https://addyosmani.com/blog/comprehension-debt/)
- [Osmani, How to write a good spec for AI agents](https://addyosmani.com/blog/good-spec/)
- [Osmani, Human judgment doesn't leave the software factory](https://addyosmani.com/blog/human-judgment-doesnt-leave-the-software/)
- [Osmani, Loop Engineering](https://addyosmani.com/blog/loop-engineering/)
- [Osmani, Own the Outer Loop](https://addyosmani.com/blog/own-the-outer-loop/)
- [Osmani, Software Factories, Light and Dark](https://addyosmani.com/blog/software-factories/)
- [Osmani, The 80% Problem in Agentic Coding](https://addyosmani.com/blog/the-80-problem-in-agentic-coding/)
- [Osmani, The Factory Model](https://addyosmani.com/blog/factory-model/)
- [Osmani, The Intent Debt](https://addyosmani.com/blog/intent-debt/)
- [Shen & Tamkin, How AI Impacts Skill Formation (arXiv)](https://arxiv.org/abs/2601.20245)
- [Simon Willison on StrongDM's software factory](https://simonwillison.net/2026/Feb/7/software-factory/)
- [StrongDM, Software Factory](https://factory.strongdm.ai/)
