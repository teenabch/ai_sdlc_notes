# W1 D4 Quiz — Harness Engineering

Answer each question before opening its answer. Questions 1–3 test recall, 4–7 are scenarios, and 8–9 are about your own build. Source: [Day4_summary.md](Day4_summary.md).

---

### 1. Definitions
Complete the sentence: "An agent is an LLM in a harness, where the harness is ___." Then name at least four of the seven harness-engineering activities that apply to *any* agent.

<details><summary>Answer</summary>

The harness is everything except the LLM: tools, loop, prompts, memory, permissions, checks.

The seven activities:
- **Context:** prompts, tools and memory ("context engineering").
- **Workflow.**
- **State.**
- **Multiple agents.**
- **Permissions:** sandboxes and approvals.
- **Evaluations and observability.**
- **Self-improvement.**

Bonus: harness engineering happens at two levels. Anthropic built Claude Code, which is a harness, and you extend that harness in each repo.
</details>

---

### 2. The six practices
Name the six harness practices the course applied to the Accountable repo, and say which file or tool each one added.

<details><summary>Answer</summary>

| Practice | Added |
|---|---|
| Shared capabilities | Already there from W1 D2 (AGENTS.md, permissions, skill, MCP); gitleaks installed |
| Repo as memory | Living `spec.md` + `docs/changes/<branch>/` |
| Enforced standards | `STANDARDS.md` + `npm run check` |
| Feedback in the loop | Stop and PreToolUse agent hooks, lefthook pre-commit, GitHub Actions CI |
| Security | gitleaks in pre-commit and CI; the make-it-fail test |
| Harness discipline | `IMPROVE.md` at Deploy |
</details>

---

### 3. Living vs per-change
Which of these files are **living** and which are **per change**? `spec.md`, `intent.md`, `plan.md`, `STATUS.md`, `STANDARDS.md`, `IMPROVE.md`. Why does AGENTS.md tell the agent to read only the *current* change folder?

<details><summary>Answer</summary>

- **Living:** `spec.md`, `STATUS.md`, `STANDARDS.md`, `IMPROVE.md` (and `REVIEW.md`, `AGENTS.md`).
- **Per change:** `intent.md`, `plan.md` (and evidence such as screenshots).

Why only the current folder: progressive disclosure. History stays available for debugging or for learning why something was done, but it doesn't fill the context. In Design, the spec is updated "as it will be once merged", and its diff is the design.
</details>

---

### 4. Scenario: the four enforcement points
For each point, give its trigger, what it runs, and its escape hatch: by hand, agent hook, pre-commit hook, CI. Which one is the real guarantee, and what does it **not** do?

<details><summary>Answer</summary>

| Point | Trigger | Runs | Escape hatch |
|---|---|---|---|
| By hand | You | `npm run check` (everything) | Your choice |
| Agent hook (`Stop`) | Agent ends a turn | `check:quick` (no e2e); failure sent back to the agent | Blocks **once**, then it may stop |
| Pre-commit (lefthook) | `git commit` | Format, lint, types, gitleaks; no tests | `--no-verify` |
| CI (GitHub Actions) | `git push` | Everything, remotely | None |

CI is the guarantee. But it does **not** block the push or a local merge; it only reports the result afterwards. Check the run is green before you `git merge`, or add branch protection.
</details>

---

### 5. Scenario: the agent goes green
You ask the agent to make `npm run check` pass. It does, and the diff shows a change to the ESLint config raising `complexity` from 15 to 30. What went wrong, what should the prompt have said, and what in the harness catches this next time?

<details><summary>Answer</summary>

It passed the check by weakening the rule. That's a silent trap: everything goes green.

The prompt should have said: "Fix what the checks find, **without weakening any rule**. If a rule doesn't suit this project, **ask me first**." Your Stop hook also tells the agent to "fix the code, not the rules".

Next time:
- Read config diffs during review.
- If it happens twice, IMPROVE.md turns it into a rule in AGENTS.md or REVIEW.md, or better, a check (for example, one that fails if a lint or coverage config changes).
</details>

---

### 6. Scenario: proving a control
You've added gitleaks. Describe the make-it-fail test step by step, including cleanup. What makes the fake key a bad test, and why do you need `-D` rather than `-d`?

<details><summary>Answer</summary>

1. `git checkout -b make-it-fail`.
2. Add `// const apiKey = "<32 random letters and digits>";` to a file.
3. `git commit`. Pre-commit must reject it.
4. `git commit --no-verify`. The commit goes through.
5. `git push fork make-it-fail`. CI must fail at the secret scan.
6. Clean up: `git checkout harness`, then `git branch -D make-it-fail`, then `git push fork --delete make-it-fail`.

A key with too little randomness (repeated or short characters) is a bad test. It falls under the entropy threshold, so gitleaks passes it and the control looks tested when it isn't. The instructor's key scored 3.65.

`-d` refuses to delete a branch that hasn't been merged; `-D` forces it.
</details>

---

### 7. IMPROVE.md and recursion
What are the four steps of the course's IMPROVE.md? When does it run, and why in the same session as the review? What makes it *recursive*, and what was the instructor's caveat?

<details><summary>Answer</summary>

The four steps:
1. Look at what went wrong: review findings, the person's corrections, what the checks caught.
2. For a mistake seen **twice**: a correction in AGENTS.md or REVIEW.md, or a suggested STANDARDS.md change. If a tool can catch it, add a check instead.
3. Remove anything out of date.
4. Improve this file. Always the last step.

**When:** at Deploy, after the review fixes and before the merge. It runs in the same session because that session still holds what went wrong.

**Recursive:** step 4 improves the improvement recipe itself, "getting better at getting better". It happens at inference time by rewriting markdown; it isn't training.

**Caveat:** nobody has yet made recursive self-improvement work properly.
</details>

---

### 8. Your build: what IMPROVE.md missed and added
The course's 4-step IMPROVE.md says "a mistake that has happened twice", but has a gap that makes "twice" hard to detect. What is it, and how did your version (and the instructor's) fix it? What *check* did your run add, and what did it find?

<details><summary>Answer</summary>

**The gap:** it has no memory of the first sighting, so a later run can't know a mistake is happening for the second time.

**The fix:** both improved versions added a **Lessons** list of mistakes seen once, with the branch name.

**Your check:** a `plan files` step in `npm run check` (`scripts/plan-files.mjs`). It fails if the branch changes a file that the change's `plan.md` doesn't name. On its first run it found `Board.tsx`, which the review had missed. That's a check catching what a review didn't.
</details>

---

### 9. Your build: proving "nothing else changed"
Your dark-mode intent said "Light mode looks exactly as it does today." How did your plan *prove* that, what silent trap did it hit along the way, and what did it do when the new contrast sweep failed light mode?

<details><summary>Answer</summary>

**The proof:** Phase 0 recorded a baseline first. A temporary Playwright spec took pixel screenshots of every light-mode screen before any colour moved. It was re-run after every phase, and deleted before the merge.

**The trap:** Playwright's default threshold (0.2) let a one-shade change through as "no difference". The fix was `threshold: 0`, plus a planted change shown to fail.

**The contrast sweep:** it failed two light-mode pairings that existed before dark mode (the Lead chip at 3.83:1, a late close date at 4.00:1). The plan stopped and handed them to the owner instead of changing light mode, which the intent forbade. They're recorded in STATUS.md.
</details>

---

### Bonus: one-liners
- Why use one agent, not a dynamic workflow, for the dark-mode build?
- What belongs in STANDARDS.md, and what doesn't?
- Why must the Stop hook block only once?

<details><summary>Answer</summary>

- A feature's parts must agree, and one agent keeps them consistent. Parallel agents suit independent work, such as repo-wide lint fixes.
- Taste no tool can check belongs there: naming, comments, abstractions, how to test. Anything a formatter, linter or type checker can enforce goes in `npm run check`. In yours, no `any` and the docstring rule could move there.
- So a failure the agent can't fix doesn't become an infinite loop. The cost: the agent may stop with checks still failing.
</details>
