# W1 D4 — Harness Engineering, Then Dark Mode Through the Six Stages

**Day type:** Practical (yellow day). Two parts, each on its own branch. **Part 1** (`harness`) applies six harness-engineering practices to the Accountable repo. **Part 2** (`dark-mode`) builds a feature through Anthropic's six stages, inside the new harness. The course's prompts are in [lecture_code/week1day4.md](lecture_code/week1day4.md). Your own Day 4 documents are in [lecture_code/plan_4/](lecture_code/plan_4/) (see §12). Why each harness file exists and how it's structured, for reuse: [code_example/agentic_coding_4.md](code_example/agentic_coding_4.md).

---

## 1. Key Takeaways

### 1.1 Core Model

1. **Harness engineering is changing everything around the LLM so the agent can take on bigger tasks reliably.** An agent is an LLM with tools in a loop to achieve a goal (W1 D2). Everything except the LLM is the harness. Harness engineering builds that scaffolding so an agent can deliver higher-value tasks reliably, safely and on its own, while you lead it and stay accountable. For any agent it has seven activities: **context** (prompts, tools, memory: "context engineering"), **workflow**, **state**, **multiple agents**, **permissions** (sandboxes, approvals), **evaluations and observability**, and **self-improvement**. It happens at two levels. Anthropic did harness engineering to build Claude Code, and you extend that harness in each repo. The course means the second level, applied to coding agents.

2. **Repo as memory: one living spec, and a folder per change.** ⭐ The Day 3 layout (one `intent.md`, `spec.md`, `plan.md`) only works for one run of the SDLC. A team of 50 working for six months needs a structure that grows. Two kinds of document:
   - **Central, kept current:** `spec.md` (the whole product as it stands) and `STATUS.md`.
   - **Per change:** `docs/changes/<branch>/intent.md` and `plan.md`. They become history once merged.

   AGENTS.md sends the agent to `spec.md` first, then only to the current change's folder. Older changes are read only when needed, for debugging or to learn why something was done. The code is still the best documentation; the docs add the *why* and tie everything together. The layout is the instructor's habit, not a standard. A repo with several subsystems might keep a `docs/` folder in each component.

3. **Enforced standards: taste goes in STANDARDS.md, rules go in checks.** ⭐ You write `docs/STANDARDS.md` yourself, about style and taste: naming, when to comment, abstractions, tests. Anything a tool can check goes into one command, `npm run check`, which fails if any step fails: format (Prettier, ruff format), lint (ESLint, ruff check), cyclomatic complexity of at most 15, types (tsc, ty), secrets (gitleaks) and every test with at least 80% unit coverage. `check:quick` skips the end-to-end tests. You can be much stricter with agents than with people: "they won't care, they'll just follow the rules." The prompt tells the agent to fix what the checks find **without weakening any rule**, and to ask first if a rule doesn't suit the project.

4. **Feedback in the loop: the same check runs at four points, and only CI can't be skipped.** An **agent hook** (Claude Code's `Stop`) runs `check:quick` before the agent can end its turn and sends failures back to it. It blocks only once, so it can't loop forever. A **git pre-commit hook** (lefthook) runs format, lint, types and gitleaks in seconds, but `git commit --no-verify` skips it. **CI** (GitHub Actions) runs everything on every push to any branch, and nobody can skip it: it's the final safety net. A second agent hook (`PreToolUse`) blocks edits to `.env`. Then **prove the controls work**: commit a fake key, watch pre-commit stop it, bypass it with `--no-verify`, push, and watch CI fail at the secret scan.

5. **Harness discipline: when the agent makes a mistake, fix the harness, not only the mistake.** `docs/IMPROVE.md` runs at Deploy, after the review fixes and before the merge. It's a post-mortem: look at what went wrong, turn a mistake seen twice into a rule in AGENTS.md or REVIEW.md or a check, remove what's out of date. Its last step is **recursive self-improvement**: improve IMPROVE.md itself, getting better at getting better. This happens at inference time, by rewriting markdown. It isn't training. The instructor says nobody has yet made recursive self-improvement work properly. On the dark-mode run it caught a plan that told the builder to commit after each phase, and a spec that lagged the code. It then improved itself: a list of mistakes seen once, a rule to report open review findings, and a record of each run in STATUS.md.

6. **The second run of the SDLC is fast, and the harness shows up at every stage.** Dark mode went Plan (`intent.md` in the change folder, at most three questions) → Design (update the living `spec.md` "as it will be once merged"; the diff *is* the design) → Build (plan, `/clear`, build; the Stop hook checks every turn) → Test (`npm run check`, screenshots, then the human looks for the first time) → Deploy (review, then IMPROVE.md, push, CI green, human merge) → Maintain (left as the assignment). The instructor deliberately didn't look at the app until the Test stage.

### 1.2 Rules & Reflexes

| Rule | Why |
|---|---|
| ⭐ When the agent makes a mistake, fix the harness so it can't happen again | Fixing only the mistake leaves the cause in place for the next change |
| Keep `spec.md` living; put intent and plan in `docs/changes/<branch>/` | One spec describes the product now; per-change files would otherwise pile up in `docs/` |
| Have AGENTS.md read the spec first and only the current change folder | Progressive disclosure: history is there when needed but doesn't fill the context |
| Write `STANDARDS.md` yourself, about style, not what a tool checks | It's your taste; formatters and linters already enforce the mechanical rules |
| ⭐ Put every check behind one command that fails if any step fails | Agent, pre-commit and CI can then all call the same thing |
| Tell the agent to fix findings without weakening a rule, and to ask first | The easy way to pass a check is to disable it |
| Make the agent's Stop hook block once only | Otherwise a failure it can't fix becomes an infinite loop |
| Treat the pre-commit hook as a fast convenience; CI is the safety net | `--no-verify` skips pre-commit; nobody can skip CI |
| Leave the end-to-end tests out of the agent hook and pre-commit | They add a minute or more; the full run is for you and CI |
| Test each control by making it fail on a throwaway branch | A check that never fires looks the same as one that works |
| Block `.env` edits with a `PreToolUse` hook | A hook enforces it on every tool call, not only when the prompt says so |
| Use parallel agents (a dynamic workflow) only for independent work | Repo-wide lint fixes split well; a feature needs one agent for consistency |
| Run IMPROVE.md after the review fixes, in the same session, before the merge | The session still holds what went wrong on this change |

### 1.3 Worth knowing

- **Where the term comes from:** Mitchell Hashimoto blogged about it early, OpenAI published "Harness Engineering", and LangChain wrote "If you're not the model, you're the harness" (agent = model + harness). Links are in the course resources.
- **Keep your personal AGENTS.md (or CLAUDE.md) short and auto memory off,** so your agent behaves like your teammates' agents, apart from personal dislikes such as emojis.
- **Many of these practices are ordinary DevOps** (pre-commit, CI). What's new is wiring them into the agent's loop, and the agent hook itself. The instructor says he's terrible at DevOps and let Claude Code do it.
- **New Claude Code commands:** `/resume` reopens a past conversation with its context. `/remote-control` lets you drive the session from the Claude phone app.
- **Dynamic workflows:** starting a prompt with "Use a dynamic workflow to" makes Claude Code split the work across several agents itself. It uses more of your plan's limits. Agents get a full day in W1 D5.
- **Instructor's timings and numbers:** the check step took ~50 min with seven parallel fixer agents and reached 98.5% coverage. `npm run check` ran 1,555 tests (764 backend, 572 frontend, 212 end-to-end) in ~2.5 min, and 1,636 tests in 2 min 43 s after dark mode. The first CI run took 14 min 6 s, and the dark-mode run 10 min 22 s. The dark-mode build took just over 30 min.
- **CI on a private repo** ran the end-to-end tests on one worker. A public fork may get two.
- **Where you are:** 40% through the program; 50% after W1 D5.

---

## 2. The Six Practices at a Glance

| # | Practice | What it means | Added to Accountable | Commit |
|---|---|---|---|---|
| 1 | **Shared capabilities** | Team setup versioned in the repo at project scope | Already there from W1 D2: AGENTS.md, permissions, brand skill, Playwright MCP. Today: install gitleaks | — |
| 2 | **Repo as memory** | Living spec + per-change folders; the code is documentation too | `docs/spec.md` rewritten for the whole product; `docs/changes/mvp/`; AGENTS.md and REVIEW.md updated | `Harness: reorganize the docs` |
| 3 | **Enforced standards** | Taste in a file; rules in checks the harness runs | `docs/STANDARDS.md`; `npm run check`, `check:quick`, `format` | `Harness: coding standards` · `Harness: npm run check` |
| 4 | **Feedback in the loop** | Checks run automatically and failures go back to the agent | lefthook pre-commit; Claude Code `Stop` and `PreToolUse` hooks; `.github/workflows/ci.yml` | `Harness: hooks` · `Harness: CI` |
| 5 | **Security** | Controls in scripts and CI; prove they fire | gitleaks in pre-commit and CI; the make-it-fail branch | — (throwaway branch) |
| 6 | **Harness discipline** | Post-mortem each change; fix the harness; improve the improvement | `docs/IMPROVE.md`, run at Deploy | `Harness: improve` |

The seven general activities (§1.1, item 1) apply to any agent. These six are the coding-agent version.

## 3. The Check at Four Points

| | By hand | Agent hook | Pre-commit hook | CI |
|---|---|---|---|---|
| **Trigger** | You type it | The agent finishes a turn (`Stop`) | `git commit` | `git push`, any branch |
| **Runs** | `npm run check`: everything | `npm run check:quick`: no end-to-end tests | Format, lint, types, gitleaks; no tests | `npm run check` plus gitleaks first, on GitHub |
| **On failure** | You decide | Failure sent back to the agent to fix | Commit rejected | Red cross on the run |
| **Escape hatch** | Up to you | Blocks once, then the agent may stop | `git commit --no-verify` | None: the final safety net |
| **Tool** | npm | Claude Code hooks in `.claude/settings.json` | lefthook (`lefthook.yml`) | GitHub Actions |

---

## 4. Terminology

| Term | Meaning |
|---|---|
| **Harness** | Everything around the LLM that makes it an agent: prompts, tools, loop, memory, permissions, checks |
| **Harness engineering** | Building and extending that scaffolding so an agent can take on bigger tasks reliably and safely |
| **Context engineering** | The context part of harness engineering: the right prompts, tools and memory in the LLM's input |
| **Self-improvement** | A step where the agent reviews what went wrong and rewrites its own markdown instructions; at inference time, not training |
| **Recursive self-improvement** | Adding a last step to the self-improvement recipe: improve the recipe itself. Not yet made to work properly by anyone, per the instructor |
| **Repo as memory** | Keep the agent's state in the repo (docs and code) so it's versioned and shared with the team |
| **Living document** | Kept current with every change (`spec.md`, `STATUS.md`), as opposed to a change's own intent and plan |
| **Change folder** | `docs/changes/<branch>/` holding one change's `intent.md`, `plan.md` and evidence |
| **Formatting** | Rewriting code to a consistent style (Prettier, ruff format) |
| **Linting** | Checks for code likely to cause bugs or too complex (ESLint, ruff check) |
| **Cyclomatic complexity** | How many paths there are through a function, roughly how many nested ifs; capped at 15 |
| **Type checking** | Static check of types (tsc for TypeScript, ty for Python) |
| **Coverage** | Share of code lines exercised by unit tests; the floor is 80% |
| **Secret scanning** | Looking for API keys and the like in code and history (gitleaks); flags strings with high entropy |
| **Entropy** | How random a string looks; gitleaks flags a generic key above a threshold (the fake key scored 3.65) |
| **Agent hook** | A coding-agent feature that runs your script on an event (`Stop`, `PreToolUse`) |
| **Git hook** | A script git runs on an event, e.g. before a commit (pre-commit) |
| **CI (continuous integration)** | Checks that run remotely on every push; GitHub Actions workflow in `.github/workflows/` |
| **Escape hatch** | A deliberate way out of a control (block once, `--no-verify`) so it can't trap you |
| **Dynamic workflow** | Claude Code dividing a task across several agents it organizes itself |

---

## 5. Frameworks & Services

| Tool | Role today |
|---|---|
| **gitleaks** | Secret scanner in pre-commit and CI; ignores the git-ignored `.env` |
| **Prettier** | Frontend formatter (JS/TS) |
| **ESLint** | Frontend linter: recommended TypeScript, React Hooks and accessibility rules, plus `complexity` |
| **Ruff** | Backend formatter (`ruff format`, Black-like) and linter (`ruff check`, rule C901 for complexity). By Astral, the makers of uv |
| **tsc / ty** | Type checkers: TypeScript compiler for the frontend; Astral's new Python type checker (beta) for the backend |
| **Vitest, pytest, Playwright Test** | Unchanged test layers, now with a coverage floor |
| **lefthook** | Manages git hooks from `lefthook.yml` |
| **Claude Code hooks** | `Stop` (run the quick check) and `PreToolUse` (block `.env` edits), registered in `.claude/settings.json` |
| **GitHub Actions** | CI: one `check` job on every push; enable workflows on your fork first |
| **Claude Code `/resume`, `/remote-control`, dynamic workflows** | Session tools shown in passing |

See [framework.md](../framework.md).

---

## 6. Commands & Prompts

Every prompt and command, in lab order: [tools_and_commands.md](tools_and_commands.md#harness-engineering-w1-d4). The course's IMPROVE.md text, which the prompt asks the agent to create exactly:

```markdown
# Improve the harness

Run this at Deploy, after the review fixes and before the merge.

1. Look at what went wrong on this change: the review's findings, what the person corrected and what the checks caught.
2. For a mistake that has happened twice, add the correction to AGENTS.md or docs/REVIEW.md, or suggest a change to docs/STANDARDS.md for the person to make. If a tool can catch it, add it to the checks instead.
3. Remove anything out of date.
4. Improve this file, so that the next round makes a better change. Keep this as the last step.
```

The instructor's own STANDARDS.md points: thoughtful naming so code reads itself; don't over-comment, comment the *why*; clean abstractions with separation of concerns; no brittle tests tied to implementation details. Other examples he gave: delete code rather than comment it out (git keeps the history); no abstraction until there are a few cases that warrant it.

---

## 7. Workflows

### 7.1 Part 1: the harness
1. **Branch.** `git checkout main` → `git checkout -b harness`. To carry on from the instructor's Day 3 instead: `git branch my-version` → `git checkout --no-track -B main origin/week1day3-end` → `git checkout -b harness`.
2. **Install gitleaks.** `brew install gitleaks` (Mac) or `winget install -e --id Gitleaks.Gitleaks` (Windows).
3. **Repo as memory.** Prompt: move intent and plan into `docs/changes/mvp/`, rewrite `spec.md` to describe the whole product (bringing in the problem statement, removing anything that makes the intent the authority), update AGENTS.md (spec first; one folder per change; read only the current one), and add a REVIEW.md line flagging code the spec doesn't describe. Don't change code. The instructor's agent also found a bug, asked, and fixed it. Check `spec.md` reads as current, with no history in it. Commit `Harness: reorganize the docs`.
4. **Standards.** Write `docs/STANDARDS.md` by hand (right-click `docs` → New File). Prompt: point to it from AGENTS.md and add a REVIEW.md line to check against it; don't change STANDARDS.md. Commit `Harness: coding standards`.
5. **Checks.** `/clear`, then the long prompt for `npm run check` (§1.1, item 3). You can lower or drop the 80% coverage. Optionally start with "Use a dynamic workflow to". Run `npm run check` yourself and read the summary. Commit `Harness: npm run check`.
6. **Hooks.** `/compact`, then prompt for the three hooks, and ask it to test each one and say how. Read `.claude/settings.json` (`PreToolUse` on Edit/Write/NotebookEdit/Bash/PowerShell; `Stop`) and the scripts it calls. Commit `Harness: hooks`; the new pre-commit hook runs on this very commit.
7. **CI.** On GitHub, open your fork's **Actions** tab and enable workflows if asked. Prompt for `.github/workflows/ci.yml`: one `check` job on every push to any branch, gitleaks first, then Node, uv and `npm run check` with the runner's Chrome; upload the Playwright report on failure; no secrets; pin `astral-sh/setup-uv` to a full version. Commit `Harness: CI`, `git push fork harness`, and watch the run go green (~15 min). Ignore GitHub's "Compare & pull request" offer: merges happen locally.
8. **Make it fail.** `git checkout -b make-it-fail`; add `// const apiKey = "<32 random letters and digits>";` at the top of `frontend/src/main.tsx`; `git commit` (pre-commit rejects it); `git commit --no-verify` (it goes through); `git push fork make-it-fail` (CI fails at the secret scan in under a minute). Clean up: `git checkout harness` → `git branch -D make-it-fail` → `git push fork --delete make-it-fail`.
9. **Improve.** Prompt: create `docs/IMPROVE.md` with exactly the course text (§6), and add an AGENTS.md line to follow it at Deploy. Commit `Harness: improve`.
10. **Merge.** `git checkout main` → `git merge harness` → `git branch -d harness`.

### 7.2 Part 2: dark mode through the six stages

| Stage | Session | Prompt (short form) | Instructor's run | Commit |
|---|---|---|---|---|
| **Plan** | `/clear` | Create `docs/changes/dark-mode/intent.md` with the given text, read it with `spec.md`, ask at most three questions, update the intent | Won stage's colour in dark mode: took the recommendation. Toggle: an icon button by the date in the top bar. Remember the choice: in the browser | `Plan: intent.md agreed` |
| **Design** | same | Read the intent, update `spec.md` to describe the product as it will be once merged, use the brand skill, concerns at the top | Concern: some brand colours don't work in dark mode. Allowed to stray from the brand for clarity. It updated the spec and the intent. Read the spec diff in Source Control: that's the design | `Design: spec.md` |
| **Build: plan** | same (17% context) | Write `docs/changes/dark-mode/plan.md`: Files that change, Order of work (phases), Risks, Proof. No code | Files, order, risks, unit tests, by-hand checks | `Build: plan.md` |
| **Build** | `/clear` | Implement the plan, write and run the Proof tests, leave the commits to me | Just over 30 min. No dynamic workflow: the changes must be consistent | `Build: dark mode` |
| **Test** | `/clear` | Run `npm run check` and fix until it passes, take the intent's screenshots with Playwright, show me | Ran `npm run check` himself (1,636 tests, 2 min 43 s), then `npm run dev`: first look. It isn't pure black, and still looks enterprise | `Test: checks and screenshots` (skip if nothing changed) |
| **Deploy: review** | `/clear` | Review this branch against main with REVIEW.md, report only, skip style | No findings | `Deploy: review fixes` (if any) |
| **Deploy: improve** | same | Follow `docs/IMPROVE.md` for this change, leave the commits to me | Found the plan told the builder to commit per phase, and the spec lagging the code. New rules in AGENTS.md and STATUS.md; IMPROVE.md improved | `Deploy: harness improved` |
| **Deploy: CI and merge** | — | `git push fork dark-mode`; if CI fails, paste the error and ask for the root cause | Green in 10 min 22 s. Then the "Would you merge it?" checklist (below) and the merge | — |
| **Maintain** | — | Use the app in both modes; add notes to STATUS.md under Ideas for later | Left as the assignment | `Maintain: ideas for later` |

**"Would you merge it?"** Colours aren't hard-coded but factored in one place · the choice is remembered after a reload · light mode is untouched (apart from decisions you made) · `spec.md` is updated · dark mode is clearly readable · the harness was improved · and is there anything *you* would add to the harness? Merge only if you can say "I am accountable for this change."

Merge: `git checkout main` → `git merge dark-mode` → `git branch -d dark-mode`.

### 7.3 Share (optional)
Ask the agent how to package it, approve the push, and check the PR on GitHub. It goes in `community_contributions/<your folder>/` with `STANDARDS.md`, `IMPROVE.md` and any other markdown you want to share, or a link to your repo.

---

## 8. Architecture Notes

**Branching for the day:**
```
Part 1:
main      ●────────────────────────────────────────────●  merge
           \                                          /
harness     ● docs ● standards ● check ● hooks ● CI ● improve
                                                 \
make-it-fail                                      ● fake key → pushed → CI red → deleted

Part 2:
main      ●──────────────────────────────────────────────────────────●  merge
           \                                                        /
dark-mode   ● plan ● design ● plan ● build ● test ● review ● improve
```
`make-it-fail` branches from `harness` after CI, and is deleted. `dark-mode` starts from `main` after the harness merge.

**Repo layout after Day 4:**
```
AGENTS.md                    spec first · current change folder · npm run check · STANDARDS · IMPROVE at Deploy
lefthook.yml                 pre-commit
.claude/settings.json        permissions + Stop and PreToolUse hooks
.github/workflows/ci.yml     one check job
scripts/                     hook scripts, check runner
docs/
├── spec.md                  living: the whole product now
├── STATUS.md                living
├── STANDARDS.md             human-written taste
├── REVIEW.md                + flags code the spec doesn't describe, + checks STANDARDS
├── IMPROVE.md               post-mortem, run at Deploy
├── TECH_STACK.md
└── changes/
    ├── mvp/                 intent.md, plan.md
    └── dark-mode/           intent.md, plan.md, screenshots
```

**What the harness changed in each stage:**

| Stage | Day 3 | Day 4 |
|---|---|---|
| Plan | `docs/intent.md` | `docs/changes/<branch>/intent.md` |
| Design | Write `docs/spec.md` | Update the living `docs/spec.md`; the diff is the design |
| Build | `docs/plan.md`, then build | Plan in the change folder; the Stop hook runs `check:quick` every turn; pre-commit on every commit |
| Test | `npm test` | `npm run check`: format, lint, complexity, types, secrets, tests, coverage |
| Deploy | Review, merge | Review, **IMPROVE.md**, push, **CI** green, merge |
| Maintain | Ideas for later | Unchanged |

---

## 9. Gotchas

| | Gotcha | Why it matters |
|---|---|---|
| ⚠️ | `git commit --no-verify` skips the pre-commit hook | Anyone, agent included, can get round it; only CI catches it |
| ⚠️ | A red CI run doesn't stop a local merge | The course merges on your machine; check the Actions tab is green before `git merge` |
| ⚠️ | The Stop hook blocks only once | After that, the agent may stop with checks still failing; read its last message |
| ⚠️ | An agent can pass a check by weakening it | Say "without weakening any rule; ask me first", and check config diffs |
| | A fake key without enough randomness isn't flagged | Use 32 random letters and digits, no repeats, or the test proves nothing |
| | `git branch -d make-it-fail` refuses | The branch isn't merged; use `-D` for a throwaway |
| | The check step can take an hour or more | Reaching 80% coverage means writing many tests; lower or drop it if needed |
| | Parallel agents still end in a long serial tail | The instructor's 50 minutes included final checks that couldn't be split |
| | GitHub Actions disabled on a fork | Enable workflows in the Actions tab before the first push |
| | CI runs Linux | It can fail on something your machine doesn't show; paste the error and ask for the root cause |
| | Plan says "commit after each phase" while the build prompt says "leave the commits to me" | A contradiction between documents; IMPROVE.md caught it on the instructor's run |
| | Claude terminal vs shell terminal | Easy to type git commands into Claude, or prompts into the shell |

---

## 10. Resources

- Course prompts: [lecture_code/week1day4.md](lecture_code/week1day4.md) (in the course repo: `course/instructions/week1day4.md`)
- Harness engineering: Mitchell Hashimoto's post; OpenAI's "Harness Engineering" blog post; LangChain's "If you're not the model, you're the harness" (links in the course resources)
- Claude Code hooks documentation (for writing a hook from scratch)
- Checkpoints: `week1day3-end` (start), `week1day4-end` (end)
- Assignments: Maintain (add an idea to STATUS.md and commit), share STANDARDS.md and IMPROVE.md in a PR, optionally post on LinkedIn

---

## 11. Course vs current facts

| Course says | Note |
|---|---|
| CI "won't complete the push unless npm run check is successful" | The push completes; CI then runs and reports a result. Without branch protection, and with local merges, a red run blocks nothing on its own |
| Astral is "now owned by OpenAI" | The instructor's statement; check before repeating it |
| ty is "still in beta… 1.0 very soon" | Check ty's current release status |
| gitleaks' threshold is "about 3.5" | Recalled by the instructor; the rule's real value is in gitleaks' config |
| Dynamic workflows, `/remote-control` | Claude Code features as shown on the day; check your version's docs for the current names |
| The video's fake key is a live `const apiKey = …` line | The written instructions make it a comment, so the app still builds |

**Mis-heard transcript terms:** "Hashimoto" → Mitchell Hashimoto · "week three, day four end" → `week1day4-end` · "ty" → Astral's type checker, written `ty` · "git push origin" → students use `git push fork` · "lefthook pre-commit" → the lefthook tool, configured in `lefthook.yml` · "minus C, minus minus ID" → `winget install -e --id`.

---

## 12. Your build

Your documents from this day are in [lecture_code/plan_4/](lecture_code/plan_4/): `STANDARDS.md`, `STATUS.md`, `IMPROVE.md`, and `dark-mode/intent.md` and `plan.md`.

**What STATUS.md gained since Day 3** ([plan_3/STATUS.md](lecture_code/plan_3/STATUS.md) → [plan_4/STATUS.md](lecture_code/plan_4/STATUS.md)):

| Change | Detail |
|---|---|
| Links follow the new layout | Every intent and plan link now points to `docs/changes/mvp/` |
| Second-review nits fixed | Activity time kept exactly; one shared matching function for page count and search; `timeline.py` no longer imports FastAPI |
| Harness Done lines | Docs reorganized · STANDARDS.md · `npm run check` · three hooks · CI · harness improved |
| Dark mode Done line | R13: how it was built, and how light mode was proven unchanged |
| New sections | **Coding Standards** (pointer) and **Hooks** (a table of every hook: when, what, where; "update this list when one changes") |
| Next | Owner checks the dark screenshots and native pickers; owner decides on three light-mode contrast shortfalls |
| Still missing | **Ideas for later.** Maintain hasn't been done yet |
| Tests | vitest 161 → 301 → 382 · pytest 349 · Playwright 112 → 123. Frontend coverage 41% → 97%, backend 98% |

**Where yours differs from the instructor's:**

| Point | Instructor | Yours |
|---|---|---|
| STANDARDS.md | Naming, comment the why, clean abstractions, no brittle tests | 11 rules: the same four, plus short single-purpose functions, docstrings on all Python, no over-defensive code, `uv run`, TypeScript strict with no `any`, a short README. Two of them (no `any`, docstrings) could be checks instead |
| Toggle | Icon button by the date in the top bar | "Dark mode" switch at the foot of the sidebar; top bar unchanged |
| Dark palette | Allowed to stray from the brand for clarity | Brand surfaces exactly (`#04232E` page, black panels); only Negotiation lifted to `#2A7690`, in dark mode only |
| Light mode unchanged | Checked by eye | Proven: a temporary Playwright pixel baseline (`threshold: 0`) after every phase, deleted before the merge |
| Contrast | Not mentioned | `styles.test.ts` and an e2e sweep check every pairing at 4.5:1; three pre-existing light-mode shortfalls found and handed to the owner rather than changed |
| Check runner | One package | ESLint in its own package (`tools/eslint/`), because typescript-eslint needs TypeScript 6 while `tsc` is TypeScript 7 |
| Stop hook | Runs `check:quick`, blocks once | Also skips when nothing changed since the last pass (a working-tree fingerprint), cuts long output from the middle, says "fix the code, not the rules" |
| `.env` guard | Blocks Edit/Write/Bash/PowerShell touching `.env` | Also any case (`.ENV`), allows `.env.example`, and blocks if the hook itself fails |
| CI | gitleaks, then `npm run check` | gitleaks over the full history with a checksum-verified binary; uploads `playwright-report/` and `test-results/` on failure |
| IMPROVE.md after one round | List of mistakes seen once, report open findings, record the run in STATUS.md | The same three, plus: "Don't commit", and name every harness file changed in the change's `plan.md` |
| New check from IMPROVE | Rules in AGENTS.md | A `plan files` step in `npm run check` (`scripts/plan-files.mjs`): fails if the branch changes a file the plan doesn't name. Its first run found `Board.tsx`, which the review had missed |
| The commit mistake | IMPROVE caught "commit per phase" in the plan | Your plan says "Commit at the end of each phase" too; your AGENTS.md now says the owner makes every commit and push |

What applies from them is in the "From my own use" sections of [doc_pattern/](../doc_pattern/README.md), in [project.md](../project.md) and in [agentic_coding_4.md](code_example/agentic_coding_4.md).

---

## 13. Next

**W1 D5: subagents and agent teams**, the first project day, and the end of Week 1.
