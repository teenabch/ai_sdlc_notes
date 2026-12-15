# Design Patterns for Coding Agents

Two parts: **workflow patterns** (how one engineer drives an agent) and **team patterns** (how a team works with agents consistently).

---

## Part 1 — Workflow patterns

### Staged intent → spec → plan → build

**Shape**
1. State the **intent**, in one paragraph: what to build and the business purpose.
2. **Spec:** the agent writes a detailed spec. The human reviews, corrects and approves it.
3. **Plan:** the agent writes a plan with **success criteria**. The human reviews, corrects and approves it.
4. **Build:** the agent builds against the approved plan.

Each gate is an explicit "don't start the next step yet" instruction. How to write and review each document: [doc_pattern/](doc_pattern/README.md).

**When to use:** Any build beyond a throwaway. It's the smallest form of an AI SDLC, and works in a chat window with no tooling.

**Course example (W1 D1):** The same pipeline-tracker intent, run one-shot vs. staged. The staged run gave stage selection on new deals, Won/Lost actions, a reset menu and a proper mobile layout. That came from the process alone, with no human edits to the documents.

**Trade-offs:** Costs extra round trips and review time. It pays off when hidden requirements matter. In the AI-Native SDLC it grows into repo documents (intent, design, plan) produced in the Plan, Design and Build stages (see [sdlc.md](sdlc.md)).

---

## Part 2 — Team patterns

*None covered yet.* Shared standards, review strategy and governance across teams come in from W1 D3 and Week 2.

---

## Choosing a pattern

Start by picking the **adoption level** the work belongs at. Higher isn't better.

| Level | Working mode | Fits when | Course coverage |
|---|---|---|---|
| 1 | Autocomplete or chat | Small edits only; the market has largely moved past this | — |
| 2 | Individual + coding agent | Personal productivity; the most common hiring expectation today (~70%) | Week 1 |
| 3 | Team + coding agents + shared SDLC | Teams that need consistent output; weighted toward senior roles | Weeks 1–2 |
| 4 | Agents as independent teammates (ticket → PR → human approval) | Well-bounded, reviewable tasks | Week 2 |
| 5 | Autonomous agent teams | A small number of projects | Week 2 (frontier) |

Within a level: use **staged intent → spec → plan → build** whenever the result matters more than speed to a first demo.
