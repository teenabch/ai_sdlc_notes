# Plan Pattern

## Purpose
Answers **how** it will be built and **how you'll know it works**. It turns the approved spec into ordered work that a fresh session can build from alone.
- **Stage:** Build (Anthropic AI-Native SDLC), its first step. You wear the engineer hat and bring judgment. See [sdlc.md](../sdlc.md).
- **File:** `docs/plan.md`, committed as `Build: plan.md` before any code.
- **Previous:** [Spec](spec_pattern.md). **Next:** build, then [review](review_pattern.md). See [README](README.md) for the full chain.

## Must contain
Four sections (W1 D3, from the handbook):

| Section | Holds |
|---|---|
| **Files that change** | Existing files that change and how; new files (scaffolding, backend, frontend, end-to-end tests) |
| **Order of work** | Phases in order. Each phase says how to begin and lists the spec IDs it delivers (traceability) |
| **Risks** | Most serious first, each with a mitigation |
| **Proof** | The unit and end-to-end tests that prove it, the by-hand checks for the human, and how each success criterion is proved |

The instructor's plan also had a list of spec corrections that writing the plan turned up.

Success criteria start in the intent. The plan's Proof says how each one is proved (W1 D1 asked for them in the plan; W1 D3 moves them up to the intent).

The test of a finished plan: **another engineer could build from `docs/plan.md` alone.**

## Good example
The instructor's Accountable plan (W1 D3), 8 phases: a shell that runs → database and sample data → API → tables and forms → record pages and timelines → pipeline → dashboard → finishing and end-to-end tests. Risks, most serious first: tests wiping real data, loss of Wi-Fi, $1 rounding differences between Python and JavaScript, slow dragging at 500 deals, Enter on a card starting a drag, an interrupted first start leaving an empty app.

Your own is [Week1/lecture_code/plan_3/plan.md](../Week1/lecture_code/plan_3/plan.md).

W1 D1: a plan can expose gaps left by earlier documents ("adding a deal is going to create a deal in a particular stage").

## Review checklist
From W1 D3. Use your judgment on how deep to go, then ask pointed questions:
- [ ] What could this break? Which step is riskiest? What did you decide against?
- [ ] **Reverse traceability:** spec ID by spec ID, which phase delivers it and which test proves it? This found ordering errors and requirements with no tests, even though the forward map looked complete.
- [ ] **Structure:** is the code layout a good foundation for growth, without over-engineered abstractions? This separated CRM code from shared plumbing.
- [ ] Where you lack the expertise: "Justify this to me in non-technical terms, with evidence."
- [ ] Read the risks: does any of them worry you? Some can be accepted for an MVP.
- [ ] Could another engineer build from this plan alone?

From W1 D1:
- [ ] Give the agent corrections before approving.

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| A plan without success criteria or proof | The agent has no finish line beyond "it runs" | W1 D1 |
| Letting the agent build before you approve | You skip the last checkpoint before code | W1 D1 |
| Trusting the agent's own traceability script | It was hand-wavy and missed errors; ask for the explicit table | W1 D3 |
| A flat code layout with concerns mixed | No obvious place for the next business area | W1 D3 |
| Building in the same session that wrote the plan | The build should follow the document, not the conversation; `/clear` first | W1 D3 |

## Prompt to generate it
```text
Read docs/intent.md and docs/spec.md and write docs/plan.md with four sections: Files that change, Order of work, Risks and Proof. Order the work in phases. Proof lists the unit and end-to-end tests. Don't write any code yet.
```
Then build it, after `/clear`, on the right branch:
```text
Implement docs/plan.md, following its order of work. Write the tests in its Proof section and run them as you go. Leave the commits to me.
```

Chat version (W1 D1):
```text
OK, that's approved. Don't start the build yet. First, please write a detailed plan with success criteria.
```

## Source
W1 D1: ad hoc SDLC demo. W1 D3: the Build stage on Accountable.

## From my own use
*Notes from writing and reviewing plans for Accountable. Not course content.*

- W1 D3 build: [plan_3/plan.md](../Week1/lecture_code/plan_3/plan.md). It has 12 phases, merged with the better parts of a second plan.
- Elements worth reusing:
  - A preamble on precedence: intent over spec over plan.
  - The current version of each library, read before first use.
  - Layout rules: `crm/` per business area, and no service or repository layers.
  - Risks marked "checked" when they were confirmed by running or reading source, each with a mitigation and a proof.
  - Each phase ends with the app running and `npm test` passing.
  - A success criteria → proof table.
  - A numbered agent browser run for the criterion that tests can't cover.
