# Lessons

The course's lessons on one page. Details live in [engineering_decision.md](engineering_decision.md) and [business_decision.md](business_decision.md).

| Theme | In one line |
|---|---|
| Gate the work with documents | The agent writes a spec and a plan, and a human approves each before the build |
| Choose autonomy deliberately | Pick an adoption level for each project; higher isn't better |
| Write the agent's standing context deliberately | Short AGENTS.md of pointers, positive rules, and memory you control |
| Choose models by your own tests | Leaderboards shortlist; your task decides |
| Count the cost to readers | AI output is judged by its total reading cost, not the author's time saved |
| Position for the market | Be strong at levels 2–3, and know where level 4 fits |

---

### Gate the work with documents
Don't let an agent jump from intent to code. Ask for a spec, then a plan with success criteria, and approve each one. The staging improves the result even when the documents aren't edited.
**Seen in:** W1 D1
**Details:** engineering_decision.md → *Gate the agent with a spec and a plan before the build*

### Choose autonomy deliberately
Adoption runs from autocomplete (1) to autonomous agent teams (5). Most projects belong at levels 2–4; full autonomy suits only a few.
**Seen in:** W1 D1
**Details:** engineering_decision.md → *Pick the adoption level for the project; don't default to maximum autonomy*

### Write the agent's standing context deliberately
Keep AGENTS.md an index that points to docs, and import only what must always load. Phrase rules as what to do. Turn off auto memory so everything the agent knows comes from files you wrote.
**Seen in:** W1 D2
**Details:** engineering_decision.md → *Keep AGENTS.md an index; import only what must always load* · *Phrase agent instructions as what to do* · *Turn off auto memory and own what the agent remembers*

### Choose models by your own tests
There's no best model, only the right one for the task. Use the intelligence vs cost Pareto front to shortlist, then test on your own work, because benchmarks are blended and can be gamed.
**Seen in:** W1 D2
**Details:** business_decision.md → *Choose models by testing on your own task, not by leaderboards*

### Count the cost to readers
A 10× gain for the author can put a small reading tax on many colleagues. Judge generated code, reports and emails by the total cost to everyone who reads them.
**Seen in:** W1 D2
**Details:** business_decision.md → *Count the productivity tax on readers*

### Position for the market
Employers mostly hire for level 2 or 3 work, and senior roles lean toward level 3. Build those skills and know when agents as teammates (level 4) fit.
**Seen in:** W1 D1
**Details:** business_decision.md → *Build skills at levels 2–3, and know where level 4 fits*
