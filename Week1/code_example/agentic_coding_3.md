# Agentic Coding Guide — the Document Set (W1 D3)

**Source:** your Accountable MVP documents in [lecture_code/plan_3/](../lecture_code/plan_3/), built with the course's prompts in [lecture_code/week1day3.md](../lecture_code/week1day3.md). Background: [Day3_summary.md](../Day3_summary.md). How to write each one: [doc_pattern/](../../doc_pattern/README.md).

A reusable guide for any project you build with a coding agent: which documents to create, why each exists, how each is structured, and in what order. The examples come from Accountable; the shapes carry over to other projects.

| Sections | Lab part | What it builds |
|---|---|---|
| 1–2 | Before you start | The file set, and why it's split this way |
| 3 | Setup | `TECH_STACK.md`: the fixed technical direction |
| 4 | Stage 1: Plan | `intent.md`: why, what, success |
| 5 | Stage 2: Design | `spec.md` + `mockups/`: exactly what, and how it looks |
| 6 | Stage 3: Build | `plan.md`: how, in what order, and how it's proved |
| 7 | Stage 5: Deploy | `REVIEW.md`: what must be true before merge |
| 8 | All stages, Stage 6 | `STATUS.md`: where it stands, how to run it, ideas |
| 9 | Throughout | How the files link (traceability) |
| 10–11 | Next project | Session flow, and how to scale it |

---

## 1. The file set

| File | Answers | Written by | Approved by | Stage | Commit |
|---|---|---|---|---|---|
| `TECH_STACK.md` | What technology, at a high level? | You | You | Before Plan | with setup |
| `intent.md` | **Why** build it, roughly what, what counts as success? | You + agent interview | You | Plan | `Plan: intent.md agreed` |
| `spec.md` | **What** exactly, requirement by requirement, and the design? | Agent | You | Design | `Design: spec.md` |
| `mockups/` | **How will it look?** Three options, then the chosen one | Agent | You (taste) | Design | `Design: chosen mockup` |
| `plan.md` | **How**: which files, what order, what risks, what proof? | Agent | You (after questioning) | Build | `Build: plan.md` |
| *code + tests* | The product | Agent, in a fresh session | You (tests + by hand) | Build, Test | `Build: the MVP` · `Test: check command` |
| `REVIEW.md` | What must be true **before it merges**? | **You only** | — | Deploy | `Deploy: review fixes` |
| `STATUS.md` | Where does it stand, how do I run it, what's next? | Agent, after every step | You read it | All; Maintain | with each stage · `Maintain: ideas for later` |
| `AGENTS.md` | What does the agent always need, and where is the rest? | You | — | Standing | setup |

All of them live in `docs/` (AGENTS.md at the root), on a branch made for the change.

## 2. Why split it this way

1. **Each file answers one question at one level of detail.** The intent stays business-level, so a non-technical owner can sign it. The spec is the contract. The plan is engineering. Mixing them means a business decision gets buried in a file only engineers read.
2. **Precedence is written down.** Your plan opens with: *"The intent wins over the spec, and the spec wins over this plan."* When two documents disagree, everyone knows which to fix. If the build finds the spec is wrong, the spec is fixed first, the owner is told, and then the code changes.
3. **Each file is a gate.** You read it and commit it before the next step starts. The git log then reads as the SDLC: `Plan → Design → Design → Build → Build → Test → Deploy`.
4. **The documents carry the context, so sessions can be thrown away.** You `/clear` before the build and before each review. A fresh session needs only the files: *"A fresh session builds from this plan. So the plan says everything that session needs beyond the intent, the spec and the chosen mockup."*
5. **IDs make it traceable.** Success criteria (1–9) → requirements (R1.1…) → phases → tests. Every link can be checked in both directions (§9).
6. **The agent's work and your judgment stay separate.** The agent writes spec and plan; you write TECH_STACK and REVIEW, and own the intent. The review policy especially has to be yours.

---

## 3. `TECH_STACK.md` — fixed direction

**Why:** So that the spec and plan make detailed choices inside boundaries you set, and don't reopen the big ones. On another project, this is where company standards go.

**Structure** (your file is about 30 lines):
```markdown
High-level stack: <frontend language/framework, folder> · <backend language/framework, folder>
How they talk: <API style>. Where data lives: <database, access layer, no raw SQL>
Library policy: prefer popular, well-supported libraries; don't hand-roll what a mature library does well
Where it runs now / later: <local now; hosted service later>
Commands (cross-platform): dev · test · seed · empty, and what each does; destructive ones ask first, --yes skips
Docs rules: which file says how to run it; which files the agent must leave alone
Testing: <unit frontend> · <unit backend> · <end-to-end>; tests use their own database
```

**Keep it high-level.** Name the frameworks and the commands; leave libraries, layouts and versions to the spec and plan. The spec stage may ask to change it (yours added `npm run empty`). Approve that explicitly.

## 4. `intent.md` — why, what, success

**Why:** It's the one document the business owner signs. Everything later traces back to it, and when documents disagree, it wins.

**Structure:**
```markdown
# Intent: <product / change>
## Problem            — what's wrong today, in the users' words (one paragraph)
## Proposed outcome   — what it is (one paragraph), then:
   ### <Sections/screens> — one bullet each: what you can see and do
   ### <Kinds of record>  — fields and relationships; values that drive behavior, as a table
   ### Sample data        — rough volumes, spread, "dates relative to seeding"
   ### Look and feel      — point to the brand skill; light/dark; target screens
## Affected users and systems — who uses it daily; who signs it off; other systems
## Constraints        — stack (link TECH_STACK), how it runs, persistence, data commands, scale, **Not in the MVP: …**
## Success criteria   — numbered, checkable; include by-hand ones and one tied to the Problem
## Open questions     — what's deliberately left to a later intent
```

**What made yours work:**
- **Rules for the edge cases, written out:** what a delete does to linked records (with counts in the warning), what happens automatically on Won (close date set, contact becomes a customer, never reverted), and what's required versus optional.
- **Numbers, not adjectives:** a probability for each stage in a table; volumes ("about 1,000 contacts, 500 deals"); "within a couple of clicks".
- **An explicit "Not in the MVP" list.** It stops the agent adding sign-in, dark mode or AI features.
- **Criterion 9:** *"Passing tests is necessary, but it isn't enough"*. The agent uses the app in a browser, then the owner has the final say.

**Prompt:**
```text
Read docs/intent.md and interview me about anything unclear or missing: scope, users, constraints and what success looks like. Then update intent.md with my answers.
```
**Before committing:** override any recommendation you disagree with; check a criterion ties back to the Problem; read every changed file in the diff.

## 5. `spec.md` + `mockups/` — exactly what, and the look

**Why:** It turns business sentences into numbered, testable requirements and a design, before any code. It's where silent assumptions get surfaced, and that's why the concerns go at the top.

**Structure** (yours is about 720 lines):
```markdown
# Spec: <product>
<one paragraph: links to intent, TECH_STACK, brand skill, chosen mockup; "if they disagree, the intent wins">

## Concerns
### Decided with the owner                 — numbered; each a tension and its resolution
### Worth knowing                          — consequences you should be aware of (no backups, library age…)
### Calls made where the intent was silent — bullets; "say if you want any of these changed"

# Part 1: Requirements
## Terms                    — a table of words that need exact meaning (open, late, expected revenue…)
## R1 … Rn                  — numbered requirements by area: records, tables, pages, behavior, screens,
                              search, deleting, data and commands, quality, failure handling, security
## Success criteria to requirements   — table: intent criterion → R IDs

# Part 2: Design
## D1 Architecture · D2 Visual design (type, color tokens, stage colors, words) · D3 Layout and navigation
## D4 Screens (wireframes) · D5 Data model · D6 API · D7 Code layout · D8 Libraries
## D9 Commands and first run · D10 Testing · D11 Build order · D12 Security · D13 Chosen design
```

**What made yours work:**
- **IDs on everything** (R2.3, D12). Tests, the plan and STATUS can all refer to them.
- **A Terms table.** "Late deal: an open deal whose close date is before today. A deal due today isn't late." One line like this prevents a class of bugs.
- **The "Calls made" list** shows each place the agent decided on its own: the most valuable lines to review.
- **A security section** written before any code (localhost only, no CORS, JSON-only, link schemes).
- **D13** records which mockup was chosen, why, and "build to it".

**Mockups:** three different HTML mockups of the key screens plus Playwright screenshots in `docs/mockups/`. Choose one or ask for a combination (yours: mockup 3's dashboard and mockup 2's board with mockup 3's cards → mockup 4). Keep the rejected ones as a record.

**Prompts:**
```text
Read docs/intent.md and write docs/spec.md with the requirements and the design for the MVP. Use the brand skill. List any concerns at the top.
```
```text
Make three different mockups of the <key screens> as HTML files in docs/mockups/, following spec.md and the brand skill. Take a screenshot of each with Playwright and save it beside the HTML.
```
**Before committing:** answer every concern; read Concerns in full; scan the rest according to risk; check it against the intent's Problem.

## 6. `plan.md` — how, in what order, with what proof

**Why:** It's the brief for a fresh build session, and the place where your engineering judgment counts most. The questions you ask here are cheaper than any fix after the build.

**Structure** (yours is about 710 lines):
```markdown
# Plan: <product>
<preamble: precedence (intent > spec > plan); "a fresh session builds from this plan";
 how this order refines the spec's build order, and why>

## 1. Files that change
### Existing files   — table: file → change (or "not changed")
### New files        — tree; each file with [phase] and a one-line purpose
### Layout rules     — where code goes and why; what never imports what; "no extra layers"
### Spec corrections — numbered gaps found while planning, already fixed in the spec

## 2. Order of work
<rules for every phase: read the docs first, use the skills, check library versions (table),
 write the phase's tests in the phase, compare screens with the mockup, update STATUS, don't commit>
### Phase N. <name>
1. … numbered steps, concrete enough to follow
**Covers** <R/D IDs, and "in part" where split>
**Done when** <observable checks: commands, outputs, tests passing>

## 3. Risks   — most damaging first; each: what goes wrong → Mitigation → Proof; "checked" if verified
## 4. Proof   — how the test command runs (layers, fail rule); unit tests by file and what they assert;
               end-to-end setup and tests; Success criteria → proof table; the agent browser run (numbered)
```

**What made yours work:**
- **"Done when" per phase.** Each phase ends with the app running and the full test command passing, so a broken phase can't carry over into the next.
- **The riskiest work is built plain first.** The board was built and measured at 500 deals before any styling.
- **Each risk paired with a mitigation and a proof**, ordered by damage, marked *checked* when confirmed by running code or reading a library's source. The top risk was "tests wipe real data", which was defended in six places.
- **Layout rules for future growth without abstraction**: a `crm/` folder per business area, shared code never imports `crm/`, and no service, repository or base classes.
- **A library version table**, plus "read the installed version's types before first use", to counter the agent's out-of-date knowledge.
- **The agent browser run** as numbered steps (fresh clone, both screen sizes, console open, restart, empty → seed, offline, `npm test` leaves the real database unchanged).

**Prompt, then the questions to ask before approving:**
```text
Read docs/intent.md and docs/spec.md and write docs/plan.md with four sections: Files that change, Order of work, Risks and Proof. Order the work in phases. Proof lists the unit and end-to-end tests. Don't write any code yet.
```
```text
What could this break? Which step is riskiest? What did you decide against?
Make a table, spec ID by spec ID: which phase delivers it and which test proves it.
Are you satisfied the structure is a good foundation for growth, without over-engineered abstractions?
I'm not an expert here. Justify this choice in non-technical terms, with evidence.
```
**The build** (on the branch, after `/clear`):
```text
Implement docs/plan.md, following its order of work. Write the tests in its Proof section and run them as you go. Leave the commits to me.
```

## 7. `REVIEW.md` — the merge gate

**Why:** The final review needs a standard set by the person who is accountable. The agent reviews against it but doesn't decide what matters.

**Structure** (yours is about 20 lines; the course's text, unchanged):
```markdown
# Review policy
<every change reviewed before merge; the reviewer reports and changes no code>
## Passes      — one separate pass each: Bugs · Security · Matches spec.md and plan.md
## Important   — what blocks the merge (breaks behavior, leaks data, breaks an AGENTS.md rule)
## Nits        — small points that don't block; at most five per review
```

**Run it:**
```text
Review this branch against main with docs/REVIEW.md. Report only, skip style.
```
```text
Record these issues in docs/STATUS.md, then fix them all, including the nits, and test again. Extend the tests to cover these and anything similar in other areas.
```
Then `/clear` and review again until nothing Important is left. Run the full test command. Then you merge (`git checkout main` · `git merge <branch>` · `git branch -d <branch>`).

**On another project,** add passes your context needs (accessibility, performance budgets, data protection rules) and write down what counts as Important for it.

## 8. `STATUS.md` — the running record

**Why:** You, a teammate or a fresh session need the current state without reading the history. AGENTS.md tells the agent to update it after every piece of work, so it stays current without you asking.

**Structure:**
```markdown
# Status
## Where it stands   — one paragraph: state, who it's with, what hasn't been tried
## Done              — one line per deliverable, linking the document it produced; review fixes listed
## Next              — what's waiting, on whom
## How to run        — for a non-technical user: install once, start, stop, sample/empty data, backups, tests
## Ideas for later   — (Maintain) one line per thing noticed while using it as a real user would
```

**What made yours work:** it says plainly what it couldn't prove (first runs on Mac and Windows). The "How to run" section is written for the person in the intent, not for the agent.

---

## 9. How the files link

```
intent.md  Success criteria 1–9
              │  "Success criteria to requirements" table (spec)
spec.md    R1.1 … R12, D1 … D13
              │  "Covers" line on every phase (plan)
plan.md    Phase 1 … 12
              │  Proof: tests by file + "Success criteria to proof" table
tests      pytest · Vitest · Playwright  +  agent browser run  +  owner check
              │
REVIEW.md  "Matches spec.md and plan.md" pass checks the code against the chain
STATUS.md  Done lines cite phases and R/D IDs; Ideas for later → next intent.md
```
Check the chain **in both directions**. The forward map (phase → IDs) can look complete while the reverse (ID → phase → test) shows gaps.

## 10. Session flow for a new project

| Step | Session | You do | Commit |
|---|---|---|---|
| Setup | — | Write AGENTS.md (pointers), TECH_STACK.md, brand or other skills; `git checkout -b <change>` | setup |
| Plan | Strong model | Draft the intent, run the interview, override defaults, read the diff | `Plan: intent.md agreed` |
| Design | Same, `/compact` | Answer concerns, then mockups; choose and record it | `Design: spec.md` · `Design: chosen mockup` |
| Plan the build | Same or fresh | Ask the four questions; revise until another engineer could build from it | `Build: plan.md` |
| Build | `/clear`, cheaper model | Check the branch; launch; watch for rabbit holes | `Build: <change>` |
| Test | `/compact` | One test command, compare with the mockup, then run it yourself and check the success criteria | `Test: check command` |
| Deploy | `/clear` per round | Write REVIEW.md; review → fix → review until clear; merge yourself | `Deploy: review fixes` |
| Maintain | — | Use it as its real user would; Ideas for later | `Maintain: ideas for later` |

## 11. Scaling it to the project

| Project | Keep | Trim |
|---|---|---|
| New product or MVP (like this) | Everything | — |
| New feature in an existing product | Intent (short), spec section for the feature, plan, REVIEW (reuse), STATUS line | Mockups unless UI changes; TECH_STACK unchanged |
| Bug fix or small change | A one-paragraph intent with a success criterion, a short plan with proof, REVIEW | Spec, mockups |
| Spike or throwaway prototype | One-paragraph intent | Everything else; don't merge it as production |

**Carries over unchanged:** precedence (intent > spec > plan); IDs and traceability; concerns at the top; the "not in scope" list; risks with mitigations and proof; the fresh-session build; a human-written review policy; the human merges.

**Changes per project:** the stack, the sections and screens, the test layers, the review passes, how much of each document you read (by size, risk and impact).
