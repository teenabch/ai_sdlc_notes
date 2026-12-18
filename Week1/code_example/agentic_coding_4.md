# Agentic Coding Guide — the Harness and the Per-Change Set (W1 D4)

**Source:** your Accountable documents in [lecture_code/plan_4/](../lecture_code/plan_4/) (`STATUS.md`, `IMPROVE.md`, `dark-mode/intent.md`, `dark-mode/plan.md`), built with the course's prompts in [lecture_code/week1day4.md](../lecture_code/week1day4.md). Background: [Day4_summary.md](../Day4_summary.md). How to write each one: [doc_pattern/](../../doc_pattern/README.md). It builds on the first-change set in [agentic_coding_3.md](agentic_coding_3.md).

A reusable guide for turning any repo into a harness for a coding agent, then running every later change through it. The examples come from Accountable; the shapes carry over to other projects.

| Sections | Lab part | What it builds |
|---|---|---|
| 1–2 | Before you start | The file set after the harness, and why it's split this way |
| 3 | Part 1: repo as memory | The living/per-change layout and the AGENTS.md lines that drive it |
| 4 | Part 1: enforced standards | `STANDARDS.md` and the one check command |
| 5 | Part 1: feedback in the loop | The agent hooks, the pre-commit hook and CI, and the Hooks table in STATUS |
| 6 | Part 1: harness discipline | `IMPROVE.md` |
| 7 | Part 2: Plan | A per-change `intent.md` |
| 8 | Part 2: Design | Updating the living `spec.md` |
| 9 | Part 2: Build | A per-change `plan.md` that proves "nothing else changed" |
| 10 | Part 2: Test, Deploy, Maintain | Evidence, review, improve, CI, merge, STATUS |
| 11 | Throughout | How the files link |
| 12–13 | Next project | Session flow, and how to scale it |

---

## 1. The file set after the harness

| File | Answers | Written by | Approved by | Kind | Commit |
|---|---|---|---|---|---|
| `AGENTS.md` | What does the agent always need, and where's the rest? | You, then IMPROVE.md | You | Living | each harness commit |
| `docs/spec.md` | What is the product **now**? | Agent | You (the diff) | Living | `Design: spec.md` per change |
| `docs/STATUS.md` | Where does it stand; what runs on its own? | Agent | You read it | Living | with each change |
| `docs/STANDARDS.md` | How do I want code written? | **You only** | — | Living | `Harness: coding standards` |
| `docs/REVIEW.md` | What must be true before a merge? | You, then IMPROVE.md | You | Living | `Deploy: …` |
| `docs/IMPROVE.md` | What went wrong, and what in the harness changes? | Course text, then itself | You | Living | `Harness: improve` · `Deploy: harness improved` |
| `docs/changes/<branch>/intent.md` | Why this change, and what counts as success? | You + agent interview | You | Per change | `Plan: intent.md agreed` |
| `docs/changes/<branch>/plan.md` | How, in what order, with what proof? | Agent | You | Per change | `Build: plan.md` |
| `docs/changes/<branch>/*.png` | The evidence the intent asked for | Agent | You | Per change | `Build:` or `Test:` |
| `package.json` scripts: `check`, `check:quick`, `format` | Does the code meet every tool-checkable rule? | Agent | You (read the output) | Config | `Harness: npm run check` |
| `.claude/settings.json` hooks + `scripts/` | What runs on the agent's events? | Agent | You (how it was tested) | Config | `Harness: hooks` |
| `lefthook.yml` | What runs on every commit? | Agent | You | Config | `Harness: hooks` |
| `.github/workflows/ci.yml` | What runs on every push? | Agent | You (a green run) | Config | `Harness: CI` |

## 2. Why split it this way

1. **Living files say what is true now; per-change files say why it changed.** A repo with many changes and many people can't have one `intent.md`. The spec, status, standards, review and improve files are updated in place; a change's intent and plan become history once merged.
2. **The agent reads the minimum.** AGENTS.md: spec first, then only the current change's folder. History is read on demand, to debug or to learn why.
3. **Taste is written by a person; rules are run by tools.** `STANDARDS.md` holds what no tool can check. Anything checkable goes into one command, so it's enforced, not requested.
4. **The same check runs at four points, cheapest first.** Agent turn → commit → push. Each local point has an escape hatch so nothing loops forever; CI has none.
5. **Mistakes change the harness.** IMPROVE.md runs on every change, so the files in this table get better each round, and so does IMPROVE.md.
6. **Automatic behavior is written down.** STATUS.md's Hooks table says what runs on its own and where, so nobody is surprised by a hook.

---

## 3. Repo as memory: the layout and its AGENTS.md lines

**Why:** So the docs work for the tenth change as well as the first, and the agent's context holds only the current one.

**Layout:**
```
AGENTS.md
docs/
├── spec.md          living: the whole product, including the problem it solves
├── STATUS.md        living
├── STANDARDS.md     living, human-only
├── REVIEW.md        living
├── IMPROVE.md       living
├── TECH_STACK.md
└── changes/
    ├── <first-change>/   intent.md, plan.md
    └── <branch>/         intent.md, plan.md, evidence
```

**AGENTS.md lines that make it work** (illustrative wording: the course prompt's requirements, plus what your IMPROVE.md run added; your actual AGENTS.md isn't in `plan_4/`):
```markdown
- Read docs/spec.md first. It describes the product as it is.
- Each change has a folder docs/changes/<branch name>/ with its intent.md and plan.md. Read only the current change's folder.
- Run npm run check before you finish. It must pass.
- Follow docs/STANDARDS.md.
- At Deploy, after the review fixes and before the merge, follow docs/IMPROVE.md.
- The owner makes every commit and push.
- A change is done only when the plan's Proof tests exist and the spec sections it touches match the code.
```
The last two lines came from your IMPROVE.md run, not the course prompt.

**Prompt:**
```text
Please reorganize the docs, ready for future changes. Move docs/intent.md and docs/plan.md into docs/changes/<first-change>/. Rewrite docs/spec.md so it describes the whole product as it stands today, bringing in the problem statement from the intent and removing anything that makes the intent the authority. Update AGENTS.md: spec.md is the first thing to read, each change has a folder docs/changes/<branch name>/ with its intent.md and plan.md, and only the current change's folder gets read. Add a line to docs/REVIEW.md to flag code that spec.md doesn't describe. Don't change any code.
```
**Before committing:** the spec reads as current, with no history; every link in STATUS.md points at the moved files (yours were all updated to `changes/mvp/`).

**For several subsystems in one repo,** give each component its own `docs/`.

## 4. Enforced standards: `STANDARDS.md` and the check command

**Why:** Your taste has to reach every agent's code without you repeating it, and checkable rules have to hold without anyone remembering to run them.

**`STANDARDS.md` skeleton** (short, in your own words):
```markdown
# Standards
## Names          — names that make the code read itself
## Comments       — say why, not what; delete dead code rather than commenting it out
## Structure      — separation of concerns; no abstraction until a few cases need it
## Tests          — test behavior, not implementation details
## Won't accept   — <your hard lines>
```
Leave out anything a formatter, linter or type checker already enforces.

**Yours** ([plan_4/STANDARDS.md](../lecture_code/plan_4/STANDARDS.md)) is a flat numbered list of 11 rules, which works just as well. Rules from it worth copying to any project:
- "Keep functions and methods short, with one purpose each."
- "Avoid overly defensive code. Handle exceptions only when necessary." It shows in your dark-mode plan, which handles an exception in one place and justifies it.
- "Test behavior, not implementation details."

Two of its rules can be checked by tools: never `any` (ESLint) and docstrings (ruff `D`). Move rules like these into the check command, so they're enforced and not only reviewed.

**The check command:** one script that runs each step and fails if any fails.

| Step | Example tools |
|---|---|
| Format | Prettier · ruff format |
| Lint, with a complexity cap | ESLint (`complexity`) · ruff check (C901) — 15 per function |
| Types | tsc · ty |
| Secrets | gitleaks, allowing the git-ignored `.env` |
| Tests with a coverage floor | the existing test command, ≥ 80% unit coverage |
| Project-specific | your build added `plan files`: every changed file named in the plan |

Plus a quick variant without the end-to-end tests, and a `format` command that fixes formatting.

**What made yours work:**
- **No rule weakened.** The prompt said so, and the work that followed was real: complex functions split, dialogs focusing their first field without `autoFocus`, exact backend types, and 140 new unit tests taking frontend coverage from 41% to 97%.
- **A version clash handled in the open:** ESLint got its own package (`tools/eslint/`) because typescript-eslint needed TypeScript 6 while `tsc` was TypeScript 7. Written into STATUS.md, so nobody "tidies" it back.

**Prompts:**
```text
Point to docs/STANDARDS.md from AGENTS.md, and add a line to docs/REVIEW.md to check changes against it. Don't change docs/STANDARDS.md.
```
```text
Add npm run check, which runs all of these and fails if any of them fails: <the steps>. Add npm run check:quick, which runs the same checks without the end-to-end tests. Add npm run format to fix the formatting. Fix what the checks find, without weakening any rule. If a rule doesn't suit this project, ask me first. Add npm run check to AGENTS.md, run it and show me the output.
```
For repo-wide fixes in Claude Code, start with "Use a dynamic workflow to".

**Before committing:** run the check yourself; read any config diff for loosened rules.

## 5. Feedback in the loop: hooks, CI and the Hooks table

**Why:** A check the agent has to remember isn't a control. Wire it into the agent's turn, every commit and every push.

| Hook | When | What yours does | Where |
|---|---|---|---|
| Agent `Stop` | The agent ends a turn | Runs the quick check (~35 s), skips if nothing changed since the last pass (a working-tree fingerprint), blocks **once** with the failure, tells the agent to fix the code not the rules, cuts long output from the middle | `.claude/settings.json` → `scripts/agent-check-on-stop.mjs` |
| Agent `PreToolUse` | Before Edit, Write, MultiEdit, NotebookEdit, Bash, PowerShell | Blocks any `.env` edit, any case, and any shell command naming `.env`; allows `.env.example`; blocks if the hook itself fails | `scripts/agent-guard-env.mjs` |
| Git pre-commit | `git commit` | Formats staged files and re-stages them, then lint, types, gitleaks (redacted output). No tests, ~2 s. Installed by `npm install` | `lefthook.yml` |
| CI | Every push, any branch | gitleaks over full history (checksum-verified binary) first, then Node, uv and the full check with the runner's Chrome; uploads test reports on failure; no secrets | `.github/workflows/ci.yml` |

**What made yours work:**
- **The hook logic is testable code.** The decisions live in `scripts/agent-hooks.mjs`, tested on every `npm test`.
- **Each hook was tested with a planted failure**, as the prompt asked.
- **A Hooks table in STATUS.md** with the rule "update this list when one is added, changed or removed", and "don't bypass them: no `--no-verify`, no `LEFTHOOK=0`".

**Prompts:**
```text
Add three hooks:
- A lefthook pre-commit hook that formats the staged files, then runs lint, types and gitleaks. Skip the tests, so that it stays quick.
- A hook for this coding agent that runs npm run check:quick when you finish a turn and sends any failure back to you to fix. It should block once and then let you stop, so it can't loop forever.
- A hook for this coding agent that blocks any edit to .env.
Test each one and tell me how you tested it. If this coding agent doesn't support one of these hooks, tell me.
```
```text
Add .github/workflows/ci.yml with one job named check that runs on every push to any branch. It installs gitleaks and runs it across the repo first, so a leaked secret fails the run straight away. Then it installs Node and uv, and runs npm run check with the Google Chrome already on GitHub's runner. If it fails, upload the Playwright report. Add no secrets.
```
**Then prove them:** on a throwaway branch, commit a fake high-entropy key (pre-commit must reject it), commit with `--no-verify`, push (CI must fail at the secret scan), and delete the branch locally (`-D`) and remotely.

## 6. `IMPROVE.md` — the harness fixes itself

**Why:** So a mistake on one change becomes a rule or a check for every later one, and the recipe for doing that gets better too.

**Structure** (yours, after one round):
```markdown
# Improve the harness
Run this at Deploy, after the review fixes and before the merge. It changes only the harness.
If review findings are still open, say so first and leave them to the review fixes.

1. Look at what went wrong: the review's findings, the person's corrections, what the checks caught.
   Read the Lessons below, so a mistake from an earlier change counts toward twice.
2. For a mistake seen twice: a correction in AGENTS.md or REVIEW.md, or a suggested STANDARDS.md change.
   If a tool can catch it, add a check instead. Name any harness file you change in the change's plan.md.
3. Remove anything out of date, here too.
4. Write this round's mistakes under Lessons, one line each, with the branch.
5. Say in STATUS.md what this run changed.
6. Don't commit: the owner commits this round's work with the change.
7. Improve this file. Keep this as the last step.

## Lessons
- `<branch>`: <a mistake seen once>
```

**What made yours work:**
- **A Lessons list** gives "twice" something to count against. The course's four steps had no memory of the first sighting.
- **A check, not a rule, where a tool can do it:** `plan files` fails if a changed file isn't in the plan, and found one the review had missed.
- **The last step stays last**, so the recipe keeps improving.

**Prompts:** create it with the course's exact text (in [Day4_summary.md §6](../Day4_summary.md#6-commands--prompts)) and an AGENTS.md line; run it with:
```text
Follow docs/IMPROVE.md for this change. Leave the commits to me.
```
**Before committing:** read the IMPROVE.md diff itself. Is the recipe better, not only longer? Is there something you'd add?

---

## 7. Per-change `intent.md`

**Why:** Each change still needs a business-level why and checkable success, but scoped to the change.

**Structure** (yours is ~40 lines):
```markdown
# Intent: <change>
## Problem                       — one or two sentences
## Proposed outcome              — one sentence
## Constraints                   — including what must NOT change, and how the design must be organized
## Decisions made with the owner — added by the interview; exact values, places and choices
## Not in this change            — the obvious next features, ruled out
## Success criteria              — the check passes; a named new test; named evidence files in the change folder
```

**What made yours work:**
- **A constraint that protects what exists:** "Light mode looks exactly as it does today, apart from the toggle."
- **A decision about proof:** "The plan checks this by comparing light-mode screenshots from before and after the change." It made the plan's first phase obvious.
- **Exact values in the decisions** (`#04232E`, `#000000`, `#2A7690`, "in dark mode only"), so the spec has nothing to guess.

**Prompt:**
```text
Create docs/changes/<branch>/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.
```

## 8. Design: update the living `spec.md`

**Why:** One spec describes the product. A change edits it to read as it will once merged, and the diff is the design.

**What to add for a change:** a new requirement area (yours: R13), new rows in existing design tables (dark values in the D2.2 token table), and fixes to anything the change exposes (D4.1's label colours).

**Prompt:**
```text
Read docs/changes/<branch>/intent.md and update docs/spec.md so it describes the product with <the change>, as it will be once this change is merged. Use the brand skill. List any concerns at the top of your reply.
```
**Before committing:** resolve the concerns (the agent may update the intent from your answers), then read the spec's diff in Source Control.

## 9. Per-change `plan.md` — prove that nothing else changed

**Why:** A change in a living product has two jobs: build the new thing, and prove the rest didn't move.

**Structure** (yours is ~250 lines; the same four sections as the first plan):
```markdown
# Plan: <change>
<preamble: which spec sections hold the behavior and values; precedence intent > spec > plan;
 "values live in the spec's table; this plan names them but doesn't repeat them";
 "no new dependency" or the case for one>

## Files that change
### Docs · ### New files · ### Existing files (table: file → change)
### Harness (from IMPROVE.md)   — every harness file the improvement round changed
## Order of work
### Phase 0: baseline          — record what must not change, and settle the unknowns that shape later phases
### Phase 1 … n                — each "Done when" re-runs the baseline; each step records its Result
## Risks                        — most damaging first; each with the phase that handles it
## Proof                        — the intent's criteria → tests; unit and e2e tables with requirement IDs; By hand
```

**What made yours work:**
- **Phase 0 baseline.** Pixel screenshots of every light-mode screen before any colour moved, compared after every phase at `threshold: 0` (the default let a one-shade change through), with a planted change shown to fail. Temporary, and deleted before the merge.
- **Phase 0 also answered a question** that decided how later phases were written (does the browser resolve CSS variables in SVG attributes?).
- **Results written into the plan** as each step finished, so the plan doubles as the build record.
- **Stop and ask when the old code fails the new rule.** The contrast sweep failed two pre-existing light-mode pairings; they went to the owner instead of changing light mode.
- **A Harness section**, required by the `plan files` check.

**Watch for:** a plan that tells the builder to commit. Yours said "Commit at the end of each phase", the same mistake IMPROVE.md caught in the instructor's run. The owner commits.

**Prompts:**
```text
Read docs/changes/<branch>/intent.md and docs/spec.md and write docs/changes/<branch>/plan.md with four sections: Files that change, Order of work, Risks and Proof. Order the work in phases. Proof lists the unit and end-to-end tests. Don't write any code yet.
```
After `/clear`:
```text
Implement docs/changes/<branch>/plan.md, following its order of work. Write the tests in its Proof section and run them as you go. Leave the commits to me.
```
One agent, not parallel ones: a feature's parts must agree.

## 10. Test, Deploy, Maintain

| Step | Session | What happens | Commit |
|---|---|---|---|
| Test | `/clear` | Agent: run the full check, fix until it passes, take the intent's screenshots. You: run the check, open the app, go through the success criteria | `Test: checks and screenshots` (skip if nothing changed) |
| Review | `/clear` | Review against REVIEW.md, report only, skip style; fix the Important findings | `Deploy: review fixes` |
| Improve | same | Follow IMPROVE.md; read its diff | `Deploy: harness improved` |
| CI | — | Push; wait for green; if red, paste the error and ask for the root cause | `Deploy: CI fix` |
| Merge | — | "Would you merge it?" Can you say "I am accountable for this change"? Merge yourself | — |
| Maintain | any | Use it; Ideas for later in STATUS.md | `Maintain: ideas for later` |

**STATUS.md for a change** (yours): one Done line that says what was built **and how the constraint was proven**, a separate line for problems found but deliberately left for the owner, and Next items for the checks tests can't make.

---

## 11. How the files link

```
intent.md (per change)   constraints · decisions · success criteria 1–3
        │  Design: update in place
spec.md (living)         R13 (behavior) · D2.2 (values) · D3, D7, D8, D10
        │  "Covers" and "Requirements" columns
plan.md (per change)     Phase 0 baseline → Phases 1–5, each "Done when" + Result
        │  Proof: criteria → tests; unit and e2e tables by requirement ID
tests + check            npm run check (static + tests + coverage + plan files)
        │  Stop hook · pre-commit · CI run it at turn, commit and push
REVIEW.md                bugs · security · spec and plan · STANDARDS · code the spec doesn't describe
IMPROVE.md               Lessons (once) → AGENTS.md / REVIEW.md / a check (twice) → itself
STATUS.md (living)       Done line per change · Hooks table · Next for the owner
```
The `plan files` check closes a loop the review left open: every file the branch changes must appear in the plan.

## 12. Session flow

| Step | Session | You do | Commit |
|---|---|---|---|
| Harness branch | — | `git checkout -b harness`; install the secret scanner | — |
| Layout | fresh | Reorganize docs; check the spec reads as current | `Harness: reorganize the docs` |
| Standards | same | Write STANDARDS.md yourself; link it | `Harness: coding standards` |
| Check command | `/clear` | Long prompt; optionally parallel agents; run it yourself | `Harness: npm run check` |
| Hooks | `/compact` | Ask how each was tested; read the scripts | `Harness: hooks` |
| CI | same | Enable Actions; push; watch it go green | `Harness: CI` |
| Make it fail | — | Fake key; pre-commit rejects; `--no-verify`; CI fails; delete the branch | — |
| Improve | same | Create IMPROVE.md; merge the harness | `Harness: improve` |
| Each change | per [§10](#10-test-deploy-maintain) | Plan → Design → Build → Test → Deploy → Maintain | the stage commits |

## 13. Scaling it to the project

| Project | Keep | Trim |
|---|---|---|
| Team repo, months of work | Everything; component `docs/` folders if there are subsystems | — |
| Solo repo with a future | Layout, STANDARDS, check command, Stop hook, CI, IMPROVE | Pre-commit if CI is fast enough |
| Feature in a harnessed repo | Per-change intent and plan, spec diff, review, IMPROVE | Mockups unless the UI changes a lot |
| Small fix | A one-paragraph intent with a criterion, a short plan with proof; the harness runs as usual | Spec diff if behavior doesn't change |
| Throwaway prototype | One-paragraph intent | The harness |

**Carries over unchanged:** living vs per-change files; spec first, current change only; taste in a human-written file, rules in one check command; the check at turn, commit and push, with CI as the net; prove each control fails; a baseline before changing anything that must not change; IMPROVE.md at Deploy with its last step kept last; the human commits and merges.

**Changes per project:** the tools behind each check step, the coverage floor, project-specific checks (personal data, plan files), the hook events your agent supports, and how strict to be.
