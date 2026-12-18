# Plan Pattern

## Purpose
Answers **how** it will be built and **how you'll know it works**. It turns the approved spec into ordered work that a fresh session can build from alone.
- **Stage:** Build (Anthropic AI-Native SDLC), its first step. You wear the engineer hat and bring judgment. See [sdlc.md](../sdlc.md).
- **File:** `docs/changes/<branch>/plan.md`, one per change (W1 D4; `docs/plan.md` in W1 D3), committed as `Build: plan.md` before any code.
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

**Don't contradict the build prompt (W1 D4).** The dark-mode plan told the builder to commit after each phase, while the build prompt says "leave the commits to me". IMPROVE.md flagged it. The human makes the commits, so a plan shouldn't schedule any.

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
| A plan that tells the builder to commit | Contradicts "leave the commits to me"; the human commits each deliverable | W1 D4 |
| Parallel agents for a feature build | Parts drift apart; one agent keeps continuity and consistency | W1 D4 |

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
W1 D1: ad hoc SDLC demo. W1 D3: the Build stage on Accountable. W1 D4: a feature plan in its change folder, built inside the harness (the Stop hook runs the quick checks every turn).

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
- W1 D4 dark mode: [plan_4/dark-mode/plan.md](../Week1/lecture_code/plan_4/dark-mode/plan.md), six phases (0–5). Worth reusing:
  - **Phase 0 records a baseline before anything changes.** A temporary Playwright spec took pixel screenshots of every light-mode screen, compared after every phase, and was deleted before the merge. Playwright's default threshold (0.2) let a one-shade change through, so it was set to 0, and a planted change was shown to fail.
  - **Phase 0 also settles a technical unknown** that decides how later phases are written (does Chrome resolve `var()` in SVG attributes?).
  - **Each phase records its Result** in the plan: what was found, not only ticked.
  - **One list of values:** the plan names tokens but points to the spec's table for their values.
  - **A Harness section** lists the files IMPROVE.md changed, because the `plan files` check fails on any file the plan doesn't name.
  - **Stop and ask the owner** when a control fails on the old code: the contrast sweep failed light mode on two pre-existing pairings, which went to the owner rather than being changed.
  - It said "Commit at the end of each phase": the same mistake as the instructor's plan. AGENTS.md now says the owner makes every commit.
