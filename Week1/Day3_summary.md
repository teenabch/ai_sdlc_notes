# W1 D3 — Anthropic's AI-Native SDLC, Built End to End

**Day type:** Theory (green day), taught as a practical one. The instructor walks Anthropic's six stages and builds the Accountable MVP at each stage, on an `mvp` branch with one commit per deliverable. The course's prompts for every stage are in [lecture_code/week1day3.md](lecture_code/week1day3.md). Your own Day 3 documents are in [lecture_code/plan_3/](lecture_code/plan_3/) (see §11). Why each exists and how it's structured, for reuse on other projects: [code_example/agentic_coding_3.md](code_example/agentic_coding_3.md).

---

## 1. Key Takeaways

### 1.1 Core Model

1. **The stage names haven't changed; the work inside them has, and so has the bottleneck.** ⭐ Plan → Design → Build → Test → Deploy → Maintain, with Maintain feeding the next Plan. Build used to be the hardest stage and is now the easiest. The effort moves to **Plan** (intent), **review** and **Test**. The engineer wears a different hat at each stage and brings something different: product owner (intent, then taste), engineer (judgment), QA engineer, reviewer and release manager (accountability), then product owner again. Each stage leaves a **deliverable** committed to the branch. Some call this role a *product engineer*. The instructor says the material is based on what job postings ask for.

2. **Plan: have the agent interview you, then own the result.** You don't write the intent alone, and you don't hand it off. You ask the agent to read `intent.md` and ask you about anything unclear or missing: scope, users, constraints and what success looks like. The interview raised the kind of question a refinement meeting would (what happens to deals when their organization is deleted?) and caught real gaps (no success criterion tied back to the problem statement). Taking every recommended answer isn't the point. The instructor overrode it twice, making organization required and choosing more pessimistic close probabilities. The intent ends with **success criteria**, because an agent can check them.

3. **Design: a spec with its concerns at the top, then three mockups to choose from.** The spec has two parts, requirements and design. It opens with the concerns, the decisions taken with you and the calls it made where the intent was silent, so that's where you look first. How much of the rest you read depends on the project's size, risk and impact. Then the agent makes three different mockups as HTML, takes Playwright screenshots, and you choose. You can also combine them: the instructor took mockup 2's dashboard and mockup 3's pipeline, asked for a better funnel, and chose the resulting mockup 4.

4. **Build: plan first, question the plan, then build it in a fresh session.** ⭐ `plan.md` has four sections: **Files that change, Order of work** (in phases), **Risks** (most serious first) and **Proof** (the tests). The engineer adds the most value here by asking pointed questions, even outside their expertise: "Justify this to me in non-technical terms, with evidence." One question about traceability (is every spec ID delivered in some phase?) found phases in the wrong order and requirements the tests didn't cover. A second question about the package layout led to a cleaner structure. Then `/clear`, "implement plan.md… leave the commits to me", and about three hours later the MVP was done. Code review was deliberately skipped until W1 D4 (harness engineering).

5. **Test: the agent proves its own work, and then you check it yourself.** You give the agent one command (`npm test`) that runs every layer of tests and fails if any test fails. The agent then uses Playwright to compare the running app with the chosen mockup and fixes what differs. Finally you run the tests, start the app, and check it against the intent's problem statement and success criteria. Passing tests are necessary but not enough.

6. **Deploy and Maintain: the agent reviews, the human merges, and production feeds the next cycle.** You write `REVIEW.md`, a review policy with separate passes for bugs, security, and conformance to the spec and plan. It defines what is Important (blocks the merge) and caps nits at five. A fresh session reviews the branch against it and only reports. You have the findings fixed, then review again, until nothing Important is left. **The human merges**: *"the agent may act up to the production gate but cannot pass it."* In Maintain, monitoring triggers a diagnosis by the agent, which may open a PR or follow a runbook, and a human decides whether it gets fixed now or later. The day's version: use the app as a salesperson and record what you notice under Ideas for later in `STATUS.md`.

### 1.2 Rules & Reflexes

| Rule | Why |
|---|---|
| ⭐ Override the agent's recommended answer where your judgment differs | Picking every default means the interview only confirmed what it would have built anyway |
| Put success criteria in the intent, including one tied back to the problem statement | They tell an agent whether the thing was built properly, in a form it can check |
| Read every change the agent made to the intent before committing | You own the intent; the agent also updates other files, such as STATUS.md |
| In a long spec, read Concerns, Worth knowing and the calls it made; scan the rest | Review depth should match size, risk and impact; for an MVP, reading every line is over the top |
| Ask for three mockups, then choose or combine | Taste works by comparing options; a single mockup gives you nothing to compare |
| ⭐ Ask for a reverse traceability table: each spec ID → the phase that delivers it | The forward map looked complete; the reverse check found ordering errors and gaps in test coverage |
| Ask "are you satisfied this is a good foundation?" about structure | It reorganized mixed concerns into a `crm/` area, while still avoiding extra abstractions |
| `/clear` before the build and before each review | The plan or REVIEW.md carries the context the step needs, so the session starts completely fresh |
| Tell the agent "leave the commits to me" | The human commits each stage's deliverable |
| Give relentless agents measurable goals, and watch for rabbit holes | It found a way to speed up the tests, but a Wi-Fi glitch it took for an app bug cost an hour |
| Write REVIEW.md yourself | The policy encodes your judgment about what matters |
| Review, fix, review again in a fresh session until it's clear | Fixes can introduce new problems; the instructor needed three review rounds |
| The human merges and raises the PR, never the agent | The accountable person passes the production gate |

### 1.3 Worth knowing

- **Model by stage:** a higher-end model (Opus class) for Plan and Design, a cheaper one (Sonnet class) for most of the Build.
- **Plan mode:** Anthropic's handbook suggests it for the planning steps. The instructor uses auto mode instead and tells the agent which file to write. He says agents now reliably change only the files they're told to, and plan mode would write into `.claude/` instead of the repo.
- **Claude Design:** the handbook uses it for Design. The instructor uses plain Claude Code so the course isn't tied to one vendor.
- **Handbook vocabulary:** it calls the intent a *proto-spec* and the stages *plays*. The course uses plain terms.
- **Course scope today:** one engineer using the SDLC for their own work (level 2). The team version comes later.
- **Timings on the instructor's run:** interview ~2 min of thinking before the first questions · spec ~15 min · mockups ~13 min · plan ~15 min · build ~3 h · test-speed fix ~1.5 h · review fixes ~1.5 h including an hour-long sidetrack.
- **Size of the build:** ~3,000 lines of Python and ~7,000 lines of TypeScript and JavaScript, excluding comments and blank lines.
- **Final test run:** 337 backend, 207 frontend, 106 end-to-end and 7 performance tests, in 1 min 17 s at 100% CPU.
- **The tech stack is pinned only so students stay in sync.** `TECH_STACK.md` gives high-level direction only. An agent could choose the stack itself.
- **Branches to catch up:** `week1day2-end` (start of the day), `week1day3-end` (end of the day).

---

## 2. The Six Stages at a Glance

| Stage | Hat | Human brings | Deliverable | Gate before commit | Commit |
|---|---|---|---|---|---|
| **Plan** | Product owner | Intent | `docs/intent.md` | Interview answered; changes read and owned | `Plan: intent.md agreed` |
| **Design** | Product owner | Taste | `docs/spec.md` + `docs/mockups/` | Concerns answered; spec checked against intent; mockup chosen | `Design: spec.md` · `Design: chosen mockup` |
| **Build** | Engineer | Judgment | `docs/plan.md` + the code | Plan questioned until another engineer could build from it alone | `Build: plan.md` · `Build: the MVP` |
| **Test** | Engineer + QA engineer | Judgment, taste | One test command, screenshots against the mockup | Human runs the tests and checks the success criteria | `Test: check command` |
| **Deploy** | Reviewer + release manager | Accountability | `docs/REVIEW.md`, review fixes, the merge | Review clear of Important findings; human merges | `Deploy: review fixes` |
| **Maintain** | Product owner | Judgment | `docs/STATUS.md` (Ideas for later) | Human decides fix now or later | `Maintain: ideas for later` |

---

## 3. Terminology

| Term | Meaning |
|---|---|
| **AI SDLC** | The software lifecycle reshaped for coding agents; same stage names, different work and documents |
| **Product engineer** | An engineer who also does product-owner and release-manager work; the "multiple hats" role |
| **Intent (`intent.md`)** | Business-level statement of the problem, outcome, users, constraints and success criteria. Handbook: *proto-spec* |
| **Plays** | The handbook's name for the stages |
| **Success criteria** | Checkable statements of what "built properly" means; the instructor always adds them to the intent |
| **Refinement meeting** | Traditional team meeting that clarifies tickets; replaced here by the agent's interview |
| **Spec (`spec.md`)** | Part 1 requirements (with IDs), Part 2 design (architecture, data model, API, screens, testing). Concerns at the top |
| **Mockup** | A static HTML page of a screen, plus a screenshot, used to choose a look; tabs mostly don't work |
| **Plan (`plan.md`)** | Files that change · Order of work · Risks · Proof |
| **Traceability** | Each requirement can be traced to the phase that builds it and the test that proves it, in both directions |
| **Proof** | The plan section listing the tests (unit, end-to-end) and the by-hand checks |
| **Review policy (`REVIEW.md`)** | The human-written rules a pre-merge review follows: passes, what counts as Important, the cap on nits |
| **Important finding** | Must be fixed before merge: breaks behavior, leaks data, or breaks an AGENTS.md rule |
| **Nit** | Small point that doesn't block the merge; at most five per review |
| **Production gate** | The point the agent may act up to but not pass; the human merges |
| **Runbook** | A written procedure for an operations issue, which an agent can follow in Maintain |
| **Branch / merge** | `mvp` branch for the change; merged into `main` and deleted at the end |
| **Fork / remote / PR** | Your copy of the repo on GitHub; a second remote pointing to it; a pull request back to the course repo |
| **`community_contributions/`** | Course repo folder where students share their documents by PR |

---

## 4. Frameworks & Services

| Tool | Role today |
|---|---|
| **Anthropic AI-Native SDLC handbook** | The process followed stage by stage. See [sdlc.md](../sdlc.md) |
| **Claude Code** | The agent at every stage: interview (multiple-choice questions), spec, mockups, plan, build, tests, review |
| **Playwright MCP** | Opened Chrome to screenshot the mockups, and to compare the running app with the chosen mockup |
| **Playwright Test, Vitest, pytest** | The end-to-end, frontend and backend test layers behind `npm test` |
| **git + GitHub** | `mvp` branch, one commit per deliverable, merge into main; a fork and a PR to share |
| **VS Code Source Control view** | Reading the agent's changes to a document before committing |
| **Claude Design** | Named as the handbook's Design tool; not used |
| **Accountable stack** (from `TECH_STACK.md`) | React + Vite + TypeScript frontend; Python 3.12 FastAPI backend run with uv; SQLite via SQLAlchemy Core; later Supabase and Render |

See [framework.md](../framework.md).

---

## 5. Commands & Prompts

Every stage prompt and git command is in [tools_and_commands.md](tools_and_commands.md#the-six-stage-prompts-w1-d3). The full branch lifecycle:

```bash
git checkout -b mvp                       # start the change
# … one commit per deliverable …
git log --oneline -7                      # check the stage commits before merging
git checkout main
git merge mvp
git branch -d mvp                         # delete it once merged
```

The review policy the course provides, which you then adapt (`docs/REVIEW.md`):

```markdown
# Review policy
Every change is reviewed against this policy before it merges. The reviewer reports its findings and doesn't change any code.
## Passes
- **Bugs:** the code does what it's meant to, including when something goes wrong.
- **Security:** no secrets or personal data are exposed, and nobody can do what they shouldn't.
- **Matches spec.md and plan.md:** the change does what those documents say, with nothing missing and nothing extra.
## Important
An Important finding must be fixed before the change merges. A finding is Important if the change breaks behavior that should work, leaks data or breaks a rule in AGENTS.md.
## Nits
A nit is a small point, such as style or naming, that doesn't block the merge. Report at most five per review.
```

---

## 6. Workflows

### 6.1 Setup
1. Optional, for sharing: fork `ed-donner/accountable` on GitHub, then `git remote add fork https://github.com/<username>/accountable.git`.
2. From your own `main`: `git checkout -b mvp`. To start from the instructor's Day 2 instead: `git branch my-day2` → `git checkout --no-track -B main origin/week1day2-end` → `git checkout -b mvp`.
3. Look at the starting docs: `docs/intent.md` (business-level, ends with success criteria), `docs/STATUS.md` ("not yet started"), `docs/TECH_STACK.md` (high-level stack).

### 6.2 Plan: sharpen the intent
1. Prompt: read `docs/intent.md` and interview me about scope, users, constraints and success, then update it.
2. Answer the multiple-choice rounds. The instructor's answers:

   | Question | Answer |
   |---|---|
   | Deleting an organization: what happens to its deals? | Keep them, shown as unlinked |
   | Deal moved to Won: set the close date to today? | Yes |
   | Show a deal's activity on its main contact's timeline? | Yes |
   | Deal won: main contact becomes a customer? | Yes |
   | Add a combined timeline to the organization page? | Yes (the problem statement needs it) |
   | Organization optional on contacts and deals? | **Overrode: required** |
   | Getting from sample data to real data? | Allow starting empty (`npm run empty`) |
   | One-command start: what's preinstalled? | Node and uv; `npm run dev` does the rest |
   | Probability of close by stage (recommended 10/25/50/75%) | **Overrode: more pessimistic, 5% → 70%** |
   | Data volume | One person's book of business |
   | Who does the end-to-end browser check? | The agent first, then the human |
   | Add a success criterion that checks the problem is solved? | Yes |

3. Review the diff in Source Control. `intent.md` and `STATUS.md` both changed; AGENTS.md tells the agent to keep STATUS current.
4. `git add .` → `git commit -m "Plan: intent.md agreed"`.

### 6.3 Design: spec, then the look
1. Compact the context (a middle ground between `/clear` and carrying on).
2. Prompt: read the intent, write `docs/spec.md` with requirements and design, use the brand skill, list concerns at the top. It took ~15 min.
3. Concerns raised and the answers: five brand colors for six stages (it reordered so Won is green and Lost is the alert color; accepted); chip size (fine); undo for an accidental drop on Won (declined for the MVP); no export, Mac-only testing, Chrome only, a human check at the end (fine for an MVP); `TECH_STACK.md` missing `npm run empty` and table migrations (approved, so the agent edited it; it hadn't touched the file unprompted).
4. Review: read Decided, Worth knowing and the calls it made; scan the requirements (the quality section had "no console errors" and "keyboard-reachable with a visible focus ring"); scan the design (architecture, libraries, data model, API, wireframes, visual design, words, testing).
5. `git commit -m "Design: spec.md"`.
6. Prompt: three different mockups of the dashboard and pipeline in `docs/mockups/`, with a Playwright screenshot of each. It took ~13 min, with Chrome visibly driven by the agent.
7. Choose: mockup 1 was polished but conventional; mockup 2 put the revenue chart front and center; mockup 3 had a treemap and a 3D funnel that were over-designed, but an excellent pipeline board. The instructor asked for mockup 2's dashboard, mockup 3's pipeline and a better vertical funnel, and approved the result, mockup 4. Have the agent record the choice and the reasons in the spec.
8. `git commit -m "Design: chosen mockup"`.

### 6.4 Build: plan, question, build
1. Prompt: read intent and spec, write `docs/plan.md` with Files that change, Order of work (phases), Risks, Proof. No code yet. It took ~15 min.
2. The instructor's plan: 8 phases (a running shell → database and sample data → API → tables and forms → record pages and timelines → pipeline → dashboard → finishing and end-to-end tests). Each phase listed the spec IDs it covers. Spec corrections were listed in the plan, not made to the spec. Risks, most serious first: tests wiping real data, loss of Wi-Fi, $1 rounding differences between Python and JavaScript, slow dragging at 500 deals, Enter on a card starting a drag, an interrupted first start leaving an empty app.
3. Question it. The instructor asked two questions:
   - **Traceability:** "Make the reverse table, spec ID by spec ID." The agent's traceability script had been hand-wavy. Nothing was missing from the plan, but some phases were out of order and some requirements weren't covered by tests. All fixed.
   - **Packaging:** "Are you satisfied the structure is a good foundation? I don't want over-engineered abstractions, but I do want room to grow." The agent reorganized: CRM code under its own package, separate from shared plumbing, and migrations in their own package. It still used one `tables.py` and one `schemas.py`, with no folder per record type.
4. `git commit -m "Build: plan.md"`.
5. Check `git branch` shows `* mvp`. `/clear`. Prompt: implement `docs/plan.md` in its order of work, write and run the Proof tests as you go, leave the commits to me. It took ~3 h. If you hit a usage limit, wait for the reset and continue in the same session.
6. Code review: skipped on purpose until W1 D4. `git commit -m "Build: the MVP"`.

### 6.5 Test
1. Prompt: make `npm test` run all unit and end-to-end tests and fail if any fail, add it to AGENTS.md, run it and fix failures. The first version took 4 min; asking for a speed-up took ~1.5 h, including a Wi-Fi rabbit hole.
2. `/compact`. Prompt: start the app, compare it with mockup 4 using Playwright, fix anything material or unexpected, show me the screenshots. It fixed component widths at different window sizes and showed side-by-side comparisons.
3. Run `npm run test` yourself (1 min 17 s, all four layers green). Then `npm run dev`, open the printed address and use every section: dashboard animation and funnel, organization edit, contact search, paginated deals with expected revenue, pipeline drag that updates the column totals, deal and organization timelines.
4. Reread the intent's problem and outcome: does the app solve them?
5. `git commit -m "Test: check command"`.

### 6.6 Deploy
1. Create `docs/REVIEW.md` from the course's policy (§5) and adjust it to your judgment.
2. `/clear`. Prompt: review this branch against main with docs/REVIEW.md, report only, skip style.
3. Round 1 found one security issue (a localhost edge case), several real bugs (too much data, closing in a certain state) and five nits (one: a search for revenue won also matched companies with "won" in their name).
4. Prompt: record these in STATUS.md, fix them all including the nits, test again, and extend the tests to similar cases elsewhere.
5. `/clear` and review again. Repeat until there are no Important findings. The instructor ran three rounds in total.
6. Check the human success criteria in `intent.md` (sharp and professional, newcomer can find things within a couple of clicks, agent used it like a salesperson). `git commit -m "Deploy: review fixes"`.
7. Run `npm test`, then `git log --oneline -7` to check the stage commits, `git checkout main`, `git merge mvp`, `git branch -d mvp`.

### 6.7 Maintain
1. Start the app and use it as a new salesperson would: add a deal, move it through the pipeline, log a follow-up.
2. Prompt: here's what I noticed: [notes]. Add these to docs/STATUS.md under Ideas for later, one line each.
3. `git commit -m "Maintain: ideas for later"`.

### 6.8 Share (optional)
Prompt: share today's documents in a pull request to `community_contributions`, following `course/for_agents/AGENT_GIT_GUIDE.md`. Approve the push when asked. On GitHub, Files changed should show five files in `community_contributions/<your folder>/`: `intent.md`, `spec.md`, `plan.md`, `REVIEW.md`, `README.md` (a pointer to your fork).

---

## 7. Architecture Notes

**Branching strategy:**
```
main  ●───────────────────────────────────────────────●  (merge)
       \                                             /
mvp     ● Plan ─ ● Design ─ ● Design ─ ● Build ─ ● Build ─ ● Test ─ ● Deploy
          intent   spec      mockup     plan      MVP      tests    review fixes
```
One branch per major change. One commit per stage deliverable. The branch is deleted after the merge. The instructor keeps `weekNdayM-end` branches as checkpoints.

**Maintain loop (handbook):**
```
production metrics → scripts watch them
   ├─ slightly off  → agent diagnoses
   └─ far off       → agent opens a PR or follows a runbook
                     → human notified → fix now, or schedule → new intent.md → Plan
```

**Accountable after Day 3:**

| Layer | What |
|---|---|
| Frontend | `frontend/`: React, Vite, TypeScript; CRM screens grouped in their own area |
| Backend | `backend/`: FastAPI under uv; CRM code in its own package beside shared plumbing; migrations a separate package |
| Data | Local SQLite file, SQLAlchemy Core, sample data on first start |
| Commands | `npm run dev` · `npm test` · `npm run seed` · `npm run empty` (root `package.json`) |
| Tests | Vitest · pytest · Playwright end-to-end · performance |
| Docs | `intent.md`, `spec.md`, `mockups/`, `plan.md`, `REVIEW.md`, `STATUS.md`, `TECH_STACK.md` |

---

## 8. Gotchas

| | Gotcha | Why it matters |
|---|---|---|
| ⚠️ | Accepting every recommended answer in the interview | The intent records the agent's defaults, not your decisions |
| ⚠️ | A plan's forward requirement map looks complete | It can still have phases in the wrong order and requirements no test covers; check the reverse map |
| ⚠️ | Passing tests read as done | The intent's success criteria include by-hand checks that no test makes |
| | A relentless agent misreads an environmental glitch | Glitchy Wi-Fi became an "app bug" and an hour-long sidetrack |
| | A speed-up request on the test suite | Turned a few minutes' work into ~1.5 h of agent time |
| | The agent changes files other than the one you named | It updates STATUS.md, which AGENTS.md tells it to do; check every changed file in the diff |
| | Mockups have dead tabs | Only the dashboard and the pipeline work; that's expected |
| | Merging into the wrong branch | Students merge into `main`; the instructor merges into `week1day3-end` |
| | Usage limit during the build | Wait for the reset and continue in the same session |
| | Skipping code review after the build | The instructor did it deliberately; W1 D4 adds the harness that guarantees code quality |

---

## 9. Resources

- Course prompts for every stage: [lecture_code/week1day3.md](lecture_code/week1day3.md) (in the course repo: `course/instructions/week1day3.md`)
- Anthropic AI-Native SDLC handbook (Anthropic website; keep it open beside you while working)
- Course repo: `github.com/ed-donner/accountable`; checkpoints `week1day2-end`, `week1day3-end`
- Agent git guide: `course/for_agents/AGENT_GIT_GUIDE.md`
- Assignments: build through all six stages; add Ideas for later; open a PR to `community_contributions`; optionally post on LinkedIn about what you built and learned

---

## 10. Course vs current facts

| Course says | Note |
|---|---|
| "People don't tend to use plan mode anymore" | The instructor's view of current practice, not a measured claim. Anthropic's handbook still recommends it |
| Node 26 is the current LTS | `TECH_STACK.md` accepts 24 or later. Check nodejs.org |
| The drag-and-drop package is "stable, unchanged for a year, heavily downloaded" | Your spec names `@dnd-kit/core`, last released December 2024. Recheck before relying on it |
| Mac-only testing in the instructor's run | Windows and Linux were untested in the instructor's build; yours was built on WSL and then checked on Windows, which was fine |

**Mis-heard transcript terms:** "Silent Calls section" → *Calls made where the intent was silent* · "Accountable with a CRM" → the `crm/` package inside the backend's `accountable` package · "won" in the nit → the stage name Won, matching company names that contain "won".

---

## 11. Your build

Your documents from this day are in [lecture_code/plan_3/](lecture_code/plan_3/): `intent.md`, `spec.md`, `plan.md`, `REVIEW.md`, `STATUS.md` and `TECH_STACK.md`. Where they differ from the instructor's:

| Point | Instructor | Yours |
|---|---|---|
| Organization on a contact | Required | Optional (a lead can come before their company); required on a deal |
| Chosen design | Dashboard from mockup 2, pipeline from mockup 3 | Dashboard from mockup 3, board from mockup 2 with mockup 3's cards (D13) |
| Plan | 8 phases | 12 phases, merged with the better parts of a second plan; layout rules and 9 spec corrections |
| Risks | About six named on screen | 19, each with a mitigation and a proof, marked "checked" where verified |
| Spec corrections | Listed in the plan only | Made to the spec before the build, listed in the plan |
| Tests | 337 pytest · 207 frontend · 106 e2e · 7 perf | vitest 161 · pytest 349 · Playwright 112 |
| Platform | Mac | Built on Linux (WSL); Windows checked and fine; Mac untried |

What applies from them is in the "From my own use" sections of [doc_pattern/](../doc_pattern/README.md) and in [project.md](../project.md).

---

## 12. Next

**W1 D4: harness engineering.** This is the code-quality review skipped today: the rules, context, hooks and checks that make the agent's output reliable.
