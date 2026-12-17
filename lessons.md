# Lessons

The course's lessons on one page. Details live in [engineering_decision.md](engineering_decision.md) and [business_decision.md](business_decision.md).

| Theme | In one line |
|---|---|
| Gate the work with documents | Spec, plan and review are approved by a human, and the human merges |
| Own the intent | Answer the interview as yourself, and end the intent with checkable success criteria |
| Review by questioning, not by reading every line | Match depth to risk; ask pointed questions and demand evidence |
| Steer relentless agents | Measurable goals make them persistent; watch for rabbit holes |
| Choose autonomy deliberately | Pick an adoption level for each project; higher isn't better |
| Write the agent's standing context deliberately | Short AGENTS.md of pointers, positive rules, and memory you control |
| Choose models deliberately | Test on your own task; strong models for planning, cheaper ones for the build |
| Count the cost to readers | AI output is judged by its total reading cost, not the author's time saved |
| Position for the market | Be strong at levels 2–3, and wear the product-owner and release hats too |

---

### Gate the work with documents
Don't let an agent jump from intent to code. It writes a spec and a plan, each approved before the next step, and you name the file to write; plan mode isn't needed. Before the merge, a fresh session reviews against a policy you wrote, and you merge yourself.
**Seen in:** W1 D1, W1 D3
**Details:** engineering_decision.md → *Gate the agent with a spec and a plan before the build* · *Name the file to write instead of using plan mode* · *Write the review policy yourself, and do the merge yourself*

### Own the intent
Have the agent interview you, and override its recommendations where your judgment differs. End with numbered success criteria an agent can check, including one tied to the problem statement and the by-hand checks tests can't make.
**Seen in:** W1 D3
**Details:** engineering_decision.md → *Override the agent's defaults in the intent interview* · *Always put success criteria in the intent*

### Review by questioning, not by reading every line
Read how much the size, risk and impact call for, always including the concerns. Then ask hard questions, such as reverse traceability, whether the structure is a good foundation, and "justify it in plain terms, with evidence", even outside your expertise.
**Seen in:** W1 D3
**Details:** engineering_decision.md → *Scale review depth to size, risk and impact* · *Question the plan pointedly, even outside your expertise*

### Steer relentless agents
Given a measurable goal, an agent loops until it gets there. The same tenacity can chase a false lead for an hour, so check on it and correct it early.
**Seen in:** W1 D3
**Details:** engineering_decision.md → *Give agents measurable goals, then watch for rabbit holes*

### Choose autonomy deliberately
Adoption runs from autocomplete (1) to autonomous agent teams (5). Most projects belong at levels 2–4; full autonomy suits only a few.
**Seen in:** W1 D1
**Details:** engineering_decision.md → *Pick the adoption level for the project; don't default to maximum autonomy*

### Write the agent's standing context deliberately
Keep AGENTS.md an index that points to docs, and import only what must always load. Phrase rules as what to do. Turn off auto memory so everything the agent knows comes from files you wrote.
**Seen in:** W1 D2
**Details:** engineering_decision.md → *Keep AGENTS.md an index; import only what must always load* · *Phrase agent instructions as what to do* · *Turn off auto memory and own what the agent remembers*

### Choose models deliberately
There's no best model, only the right one for the task. Shortlist from the Pareto front and test on your own work. Spend on a stronger model for planning and design, and use a cheaper one for most of the build.
**Seen in:** W1 D2, W1 D3
**Details:** business_decision.md → *Choose models by testing on your own task, not by leaderboards* · engineering_decision.md → *Use a stronger model for plan and design, a cheaper one for the build*

### Count the cost to readers
A 10× gain for the author can put a small reading tax on many colleagues. Judge generated code, reports and emails by the total cost to everyone who reads them.
**Seen in:** W1 D2
**Details:** business_decision.md → *Count the productivity tax on readers*

### Position for the market
Employers mostly hire for level 2 or 3 work, and senior roles lean toward level 3. The engineer's value has moved to intent, taste, review and accountability, so practice the product-owner and release-manager roles too.
**Seen in:** W1 D1, W1 D3
**Details:** business_decision.md → *Build skills at levels 2–3, and know where level 4 fits* · *Build product-owner and release-manager skills, not only coding*
