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
**The reasoning:** Auto memory stores notes outside the project, which the instructor finds confusing and which can leak between projects. Writing the files yourself keeps full control of what the agent knows.
**Limits:** A preference, not a safety rule; some people find auto memory useful.
**Quote:** *"I don't want it to have leakage between different projects I work on. I want to have complete control over the memory, so I turn auto memory off."*
