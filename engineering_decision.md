# Engineering Decisions

How the instructor decides on workflow, harness design, tooling, architecture, code practice, review and failure modes.

---

### Gate the agent with a spec and a plan before the build
**Source:** W1 D1 — ad hoc SDLC demo in claude.ai
**Attribution:** Demonstrated
**The habit:** Tell the agent not to build yet; have it write a spec, then a plan with success criteria, and approve each before the build.
**The reasoning:** Going stage by stage, with a human owning each document, gave a better result than a single prompt, even though the documents weren't edited.
**Limits:** Throwaway prototypes where speed to a first demo matters more than completeness.
**Quote:** *"Just by virtue of taking it through this process, having a bit more discipline about going stage by stage, and also having the human ownership… you get a better outcome."*

### Pick the adoption level for the project; don't default to maximum autonomy
**Source:** W1 D1 — the five levels of adoption
**Attribution:** Stated
**The habit:** Decide how autonomous the agents should be for each project; most projects belong at levels 2–4.
**The reasoning:** Fully autonomous agent teams suit only a few projects; most work needs a person in the loop.
**Limits:** Projects that are well bounded and easy to check may justify level 5.
**Quote:** *"Higher is not necessarily better… There will be some projects perhaps where that makes complete sense, but not for many."*

### Keep AGENTS.md an index; import only what must always load
**Source:** W1 D2 — AGENTS.md and progressive disclosure
**Attribution:** Stated
**The habit:** Point to docs from AGENTS.md instead of pasting or `@`-importing them; import only content that must be in every session, such as coding standards.
**The reasoning:** A pointer costs a few tokens and lets the agent decide, from its current task, whether to read the doc. An import inlines the whole file into every session, so it fills the context window with noise.
**Limits:** The agent may not open a doc it needed; when that happens, reword the pointer or import that one file.
**Quote:** *"I recommend most of the time, use progressive disclosure, let the agent make the decision. And the obvious exception might be something like coding standards that you absolutely need to be in context always that you might import instead."*

### Phrase agent instructions as what to do
**Source:** W1 D2 — AGENTS.md pro tips
**Attribution:** Stated
**The habit:** Write AGENTS.md and CLAUDE.md rules as positive instructions rather than prohibitions.
**The reasoning:** Agents follow positive directions more reliably than "don't" rules.
**Limits:** Hard prohibitions, such as never reading secrets, belong in deny permission rules, not only in prose.
**Quote:** *"Tell the agent what it should do, more often than you tell it things that it must not do. They just tend to follow those directions better."*

### Turn off auto memory and own what the agent remembers
**Source:** W1 D2 — Claude Code first run
**Attribution:** Stated
**The habit:** Switch off Claude Code's auto memory (`/memory`) and keep the agent's standing knowledge in files you write.
**The reasoning:** Auto memory stores notes outside the project, which the instructor finds confusing and which can leak between projects. Writing the files yourself keeps full control of what the agent knows. It also keeps your agent close to your teammates' agents: they share the repo's files, so your personal AGENTS.md should stay very short, holding only personal dislikes such as emojis (W1 D4).
**Limits:** A preference, not a safety rule; some people find auto memory useful.
**Quote:** *"I don't want it to have leakage between different projects I work on. I want to have complete control over the memory, so I turn auto memory off."* · *"I don't want too much of a difference between the way I use a coding agent and any of my teammates."* (W1 D4)

### Override the agent's defaults in the intent interview
**Source:** W1 D3 — Plan stage, the intent interview
**Attribution:** Demonstrated
**The habit:** Have the agent interview you on the intent, and pick your own answer wherever your judgment or taste differs from its recommendation.
**The reasoning:** Taking every recommended answer only confirms what the agent would have assumed. The value comes from the decisions the human makes differently (here: organization required, pessimistic close probabilities).
**Limits:** For softball questions the recommendation is often plainly right; take it and move on.
**Quote:** *"So the human has some input. We're not just going to go with the defaults all the way through… And that is a good example of judgment right there."*

### Always put success criteria in the intent
**Source:** W1 D3 — Plan stage, reviewing `intent.md`
**Attribution:** Stated
**The habit:** End every intent with numbered success criteria, including one that ties back to the problem statement and the by-hand checks no test can make.
**The reasoning:** Success criteria say whether something has been built properly, in a form an agent can check. Later documents can then trace back to them.
**Limits:** Criteria that only check features can pass while the problem stays unsolved; passing tests are necessary but not enough.
**Quote:** *"Success criteria tell you whether or not something has been built properly and it's something which an agent can easily check. Always good to have success criteria."*

### Scale review depth to size, risk and impact
**Source:** W1 D3 — Design stage, reviewing `spec.md`
**Attribution:** Stated
**The habit:** Decide how much of each agent-written document to read from the project's size, risk and impact; always read the concerns and the calls it made on its own, and scan the rest.
**The reasoning:** You're accountable for the deliverable, but reading every line of a long spec for an MVP is over the top. The concerns are where the decisions are.
**Limits:** High-risk or high-impact work justifies reading line by line.
**Quote:** *"It depends on the project. It depends on the size and scale of the project, the level of risk and the level of impact if something were to go wrong in the spec."*

### Question the plan pointedly, even outside your expertise
**Source:** W1 D3 — Build stage, reviewing `plan.md`
**Attribution:** Stated + Demonstrated
**The habit:** Before approving a plan, ask tough questions: reverse traceability, whether the structure is a good foundation, and "justify this in non-technical terms, with evidence" where you aren't the expert.
**The reasoning:** Like a non-technical manager, you stay accountable by asking hard questions, not by reading every line. A reverse traceability question found phases out of order and untested requirements. A structure question separated CRM code from shared plumbing.
**Limits:** Use judgment on how deep to go, or the review becomes the bottleneck.
**Quote:** *"I can say, I'm not a front-end expert, but justify to me why you're making this choice. Explain it in non-technical terms with evidence. Those are the kinds of hard questions that you have to ask."*

### Use a stronger model for plan and design, a cheaper one for the build
**Source:** W1 D3 — Plan stage, side comment on model choice
**Attribution:** Stated
**The habit:** Run Plan and Design on a higher-end model (Opus class) and most of the Build on a cheaper one (Sonnet class).
**The reasoning:** The early stages decide what gets built, so they get the most capable reasoning. The build is the bulk of the tokens.
**Limits:** Depends on your plan and budget; not shown switching mid-day.
**Quote:** *"I would suggest the norm is to pick a higher-end model like Opus for these first couple of stages like planning and designing, and then use a model like Sonnet for most of the build, for the actual coding."*

### Give agents measurable goals, then watch for rabbit holes
**Source:** W1 D3 — Test stage, speeding up `npm test`
**Attribution:** Demonstrated
**The habit:** Give the agent a goal it can measure, and check on it while it works, correcting it early when it chases a false lead.
**The reasoning:** With a measurable goal, agents loop with tools until they reach it. The same tenacity can take them down a sidetrack: a Wi-Fi glitch it took for an app bug cost about an hour.
**Limits:** Unattended long runs (a three-hour build) still work; the risk is wasted time, not a wrong result.
**Quote:** *"When you give coding agents a goal and it's a measurable goal, something it can evaluate, they are relentless… And the bad is that their tenacity can get the better of them."*

### Write the review policy yourself, and do the merge yourself
**Source:** W1 D3 — Deploy stage, `REVIEW.md` and the merge
**Attribution:** Stated
**The habit:** Write `REVIEW.md` yourself, have a fresh agent session review against it (report only) until nothing Important is left, then merge yourself.
**The reasoning:** The review policy is your judgment about what matters, because you're accountable for the quality. The agent may act up to the production gate but can't pass it.
**Limits:** This isn't a code-quality review; that harness comes in W1 D4.
**Quote:** *"And then someone does the merge. And it shouldn't be the agent. It needs to be the human that's accountable."*

### Name the file to write instead of using plan mode
**Source:** W1 D3 — Build stage, writing `plan.md`
**Attribution:** Stated
**The habit:** Stay in auto mode for planning steps and tell the agent which file to write and not to write code yet.
**The reasoning:** Agents now reliably change only the files they're told to, and the planning documents belong in the repo, not in `.claude/`.
**Limits:** The instructor's view of current practice; Anthropic's handbook still suggests plan mode.
**Quote:** *"People don't tend to use plan mode anymore because these coding agents are very reliable when it comes to only changing files that they're instructed to change."*

### Fix the harness, not just the mistake
**Source:** W1 D4 — harness discipline, IMPROVE.md
**Attribution:** Stated
**The habit:** Whenever the agent gets something wrong, change the harness (AGENTS.md, REVIEW.md or a check) so that kind of mistake can't happen again, and run a post-mortem (IMPROVE.md) at Deploy on every change.
**The reasoning:** Fixing only the mistake leaves its cause for the next change. Turning a mistake seen twice into a rule, or better a check, makes the harness better with every change. Its last step improves the recipe itself.
**Limits:** Wait for a second sighting before adding a rule, or the harness fills with one-off rules. Recursive self-improvement is unproven: per the instructor, nobody has yet made it work properly.
**Quote:** *"When your agent makes a mistake, don't just fix the mistake, fix the harness, so that mistakes like that will never happen again."*

### Be strict with agents: enforce standards as checks
**Source:** W1 D4 — enforced standards, `npm run check`
**Attribution:** Stated (from experience at JPMorgan)
**The habit:** Set strict, mechanical rules (lint, a complexity cap, a coverage floor) in checks the harness runs, and tell the agent to fix what they find without weakening any rule.
**The reasoning:** A top-down limit on cyclomatic complexity caused uproar among engineers, who found the one-size rule beneath them. Agents have no such qualms: they rewrite laboriously and tenaciously until the rule passes, so standards too strict for people are fine for agents.
**Limits:** One-size rules don't fit every case. Have the agent ask before it treats a rule as unsuitable, rather than loosen it quietly.
**Quote:** *"You can be quite conservative, quite mean about how strict you are with these kinds of rules. And they won't care, they'll just follow the rules."*

### Keep one living spec; put intent and plan in a folder per change
**Source:** W1 D4 — repo as memory, reorganizing the docs
**Attribution:** Stated
**The habit:** Keep `spec.md` and `STATUS.md` current with every change. Give each change `docs/changes/<branch>/` for its intent and plan, and have the agent read the spec first and only the current change's folder.
**The reasoning:** One intent, spec and plan works for one run of the SDLC, not for 50 people working for six months. The spec describes the product now; a change's intent and plan are its history, read only when debugging or asking why. The code is still the best documentation; the docs add the why and tie it together.
**Limits:** Not a standard, the instructor's habit. A repo with several subsystems may be better off with a `docs/` folder in each component. When the spec grows too big, split it and use progressive disclosure.
**Quote:** *"spec.md… should be a living, breathing document that we should just keep updating every time we change the system… intent.md and plan.md are a different kind of document. They belong with each change."*

### Layer checks by cost; treat CI as the only guarantee
**Source:** W1 D4 — feedback in the loop: hooks and CI
**Attribution:** Stated
**The habit:** Run one check command at several points: the quick version in the agent's Stop hook (blocking once) and a pre-commit hook, both without the slow end-to-end tests, and the full suite in CI on every push.
**The reasoning:** Fast checks give the agent feedback without slowing every turn. Escape hatches stop a control trapping the agent in an infinite loop. Because local controls can be bypassed (`--no-verify`), CI is the one that always runs: the final safety net.
**Limits:** CI reports after the push; it doesn't block it. With local merges, check the run is green before merging, or add branch protection.
**Quote:** *"The pre-commit hook, it's possible to get round it… But the continuous integration piece will always run. No way around that. That is our final safety net."*

### Use parallel agents only for independent work
**Source:** W1 D4 — the check step (dynamic workflow) vs the dark-mode build
**Attribution:** Demonstrated + Stated
**The habit:** Split repo-wide, independent work (fixing lint and adding tests across many folders) across parallel agents; build a feature with one agent.
**The reasoning:** Independent pieces parallelize well (seven fixer agents at once). A feature's parts have to agree with each other, which one agent keeps consistent.
**Limits:** Parallel agents use more of your plan's limits, and a serial tail remains: the run still took ~50 min because final checks couldn't be split.
**Quote:** *"Dynamic workflows works best when you have a lot of stuff to run in parallel that's relatively independent. We don't really have that here. We want it all to work together to make sure there's continuity and consistency."*
