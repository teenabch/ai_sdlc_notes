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
