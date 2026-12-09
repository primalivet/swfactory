## SWF - Metaphor might be wrong

__Are we automating away software design - innovative and tailored solutions__

As the metaphor is taken from traditional factories into software factories we’ve defined the source code as being the product. That might be wrong. 

The expensive part of a traditional factory is production, design is the cheap part, and where the iteration happens. For in software source code might be design, then the compiled output is the “product”. 

So a conclusion can be that programming is a design activity, including debugging, testing etc. It’s software equivalent of refining a product design. Especially since software engineering is a discipline of design engineering. 

So the overhanging risk here is that we automate away the design part rather than the building part. 

In this line of thought “building” is almost free and design is almost removed as it’s generalized.

Jack Reeves “What is Software Design” https://www.developerdotstar.com/mag/articles/reeves_design.html

## SWF - Metaphor might be wrong

__Source code is the blueprint, not the product.__

As we can argue that “construction” is almost free for software all the effort in software is design, and design needs creativeness and talent. 

Creative process are not easily planned, so the predictability that traditional engineering methodologies promise, like “factory” (input -> perfect output) might be an impossible target in software.
 
“Stop trying to run software like a construction project”

Martin Fowler New Methodology (rephrased) https://martinfowler.com/articles/newMethodology.html

Main argument is that traditional construction use detailed blueprints, in software that is source code.

This is also supported by Dave Farley 

“Software development, unlike all physical production processes, is wholly an exercise in discovery, learning, and design. “

Dave Farley in Modern Software Engineering

- What is Modern Software Engineering https://www.davefarley.net/?p=352
- Modern Software Engineering http://modernsoftwareengineering.co.uk/
https://algoritmos-iii.github.io/assets/bibliografia/modern-software-engineering-intro.pdf

Going deeper Farley’s has 2 distinct problems in physical engineering. 
1. For a bridge you need to work out how it will work
2. Then do the risky, slow and expensive process of building it.

In software we only have the first. Production is just a “build”, compiling source code into bytes. This means we already have a factory: source code -> compiler -> package -> deployment. It’s been automated over the last 2 decades.

Agents automate the “other side” of the factory, the design. They produce and revise design.

Rob West

## SWF - Metaphor might be wrong

__Software is only a design problem, not a production problem.__

For manufacturing we start with someone knowing what should be made, with precise drawings. In software things like system structure, tradeoff between constraints. That is one problem.

“A ticket is not an engineering drawing”.
Rob West.

The second problem is that requirements is more of a hypotheses than “raw material”. Anyone who as built software long enough know that requirements contain uncertainty, invalid assumptions and gaps. The act of writing source code generates knowledge   for these gaps, assumptions and uncertainties and changes our understanding of “what we want”.

So a factory model expect “spec in, software out”, but design and design engineering expects the specification to evolve and change as we learn.

A third problem is that agent output is different all the time. For a give spec we get different output for every time we ask. This is good for design, terrible for “production”.

A fourth problem is a factory demand a steady queue well defined work orders (tickets, issues etc). That creates pressure to turn uncertainty into precise tickets earlier than what our knowledge support. And the agent will never adress the uncertainty, it’ll happily guess and proceed with the “hidden” ambiguity that lies in its input. That often produce a well tested, good looking implementation of the wrong thing.

## SWF - What does AI acceleration mean?

When AI accelerates code production, it amplifies an organization existing strengths and weaknesses. DORA’s analysis mean that teams have adopted AI for speed but systems around them has not caught up. The value comes from the underlying organizational systems rather than from the AI tools. 

Google Cloud, DORA report - State of AI assisted Software Development 2025 
https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf

In software factories more code faster is always better. But data from DORA report suggest that code is intermediate artifact. The codes value depend on everything around it, quality of design decisions, fast feedback of a change as good or bad.

Another take here comes from DX’s “State of AI Impact in Engineering Q2 2026 Report”

“While AI tools are delivering measurable speed, our data suggests that reclaiming capacity for new features requires clearing organizational friction, rather than assuming AI will lead to innovation.”

“...analysis shows that while AI output has a powerful link to AI-driven time savings, it does not reliably translate into a higher innovation ratio.”

AI accelerates output, not innocation https://newsletter.getdx.com/p/ai-accelerates-output-not-innovation

State of AI Impact in Engineering: Q2 Report https://getdx.com/report/State-of-AI-Impact-in-Engineering-Q2-Report/

## SWF - What is success?

“Success is measured not by how many features an engineer ships; that's a failure metric. It's measured by the percentage of all changes that are shipped automatically, and at what cost.”

We are now factory engineers, not product engineers, Zach Lloyd https://www.warp.dev/blog/we-are-now-factory-engineers-not-product-engineers

If agents produce 10x of what engineers do in terms of changes (counting pull requests, story points, features) then the metric of “features shipped” tells us less and less. The relevant economic measure for software should be what they always should have: “is the product performing better?”, “are customers getting more value?”, “has risk gone down?” and “is the organization learning faster?”.

## SWF - Not all wrong

There might still be parts of software that is production-like, standardization, automation are the things we borrowed from “factories” already such as build pipelines, provisioning environments, running tests suites, dependency upgrades, migrations, formatting, static analysis and more.

These kind of automations and standardizations is what makes agents able to “verify” and seemingly succeed. 

A clear example of this is the Spotify and Anthropic article about saving 90% of developer time when doing workflow migrations. They applied AI as an accelerator to a problem where the design solution already existed, but the remaining effort was repetitive. The AI’s work could clearly be verified against the solution design.

Spotify cuts migration time by 90% with Claude Agent SDK - Spotify, Anthropic https://claude.com/customers/spotify


The overarching distinction is also drawn by Nanette Brown. She separates manufacturing value streams as production oriented, meaning they execute from a finalized specification. Software development value streams on the other hand mixes discovery oriented activities such as refinement, architecture, technical spikes and exploration testing with production oriented tasks such as builds, configuration management, regression testing, coding to well established patterns.

Taking DevSecOps to the Next Level with Value Stream Mapping, Nanette Brown, Software Engineering institute https://www.sei.cmu.edu/blog/taking-devsecops-to-the-next-level-with-value-stream-mapping/

## SWF - Some conclusion

Focus on discovery-oriented tasks and intent

If we do Software Factories, we should build them for the parts of software engineering that are actually production. We should not mistake the factory for software engineering itself.

We should focus software engineering on the exploration parts such as prototypes, design, specifications, intent and judgement of result. New bottlenecks will be software design and keeping up the queue of high quality specifications/blueprints with clear intent. 

Agents as collaborators in discovery-oriented tasks

If we use agents as software designers instead rather than assembly line workers, the value lies in their offer to cheaply experiment, prototype, form an hypothesis about solutions, implementation exploration.  So we can design with agents to decrease the cost of solution design as well.

But the remaining work will increase in value proportionally to the things we collapse. Understanding the domain, choosing the right architecture, making trade-offs, verifying behavior, deciding if a solution actually solves a given problem. These are things that has to be essential in a software factory, but most solutions pushes to the edge.

So “input” and “quality gates” are the core of a software factory, not building code autonomously.

https://robwest.info/articles/the-agentic-software-factory-is-the-wrong-metaphor/
