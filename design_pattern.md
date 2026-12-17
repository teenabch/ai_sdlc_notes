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

**Trade-offs:** Costs extra round trips and review time. It pays off when hidden requirements matter. In the repo it grows into the six-stage branch below.

### Six-stage SDLC on a branch

**Shape**
1. `git checkout -b <change>` for each major change.
2. Run Plan → Design → Build → Test → Deploy. Each stage leaves a document or evidence in `docs/`.
3. The human reviews each deliverable and commits it with a stage-named message (`Plan: intent.md agreed` … `Deploy: review fixes`). The agent is told "leave the commits to me".
4. Run the tests once more, then the human merges into `main` and deletes the branch.
5. Maintain: use the product, record ideas in STATUS.md, and start the next intent from them.

Stage-by-stage detail: [Week1/Day3_summary.md](Week1/Day3_summary.md#2-the-six-stages-at-a-glance). The framework: [sdlc.md](sdlc.md).

**When to use:** Any change big enough to need an intent: an MVP, or a new business area.

**Course example (W1 D3):** The Accountable MVP took seven commits on `mvp`, merged into `main`. `git log --oneline -7` reads as the stage history.

**Trade-offs:** Hours of agent time (the build alone was ~3 h) and real review effort. Git is a hurdle for some, but the agent can explain it and run it. This is the individual form (level 2); the team form comes later.

### Intent interview

**Shape:** Give the agent the draft intent and ask it to interview you about what's unclear or missing (scope, users, constraints, success). Answer its multiple-choice rounds, overriding its recommendations where you disagree. Then read the diff and commit.

**When to use:** Every Plan stage, starting from a draft or from an empty file.

**Course example (W1 D3):** Three rounds of four questions. They settled delete behavior, the close date on Won, timeline scope, and a contact becoming a customer on Won. They added an organization timeline and a success criterion tied to the problem. The instructor overrode two answers: organization became required, and the probabilities more pessimistic.

**Trade-offs:** Quick to do. If you pick every recommendation, you learn only what the agent would have assumed anyway, though at least it's now written down.

### Generate three mockups, choose or combine

**Shape:** Ask for three *different* HTML mockups of the key screens, following the spec and the brand skill, with a Playwright screenshot each. Compare them, choose one or ask for a combination, and record the choice and reasons in the spec.

**When to use:** The Design stage of anything with a UI, where taste is the human's contribution.

**Course example (W1 D3):** Mockup 1 was conventional, 2 balanced, and 3 over-designed but with the best board. The instructor chose mockup 4: mockup 2's dashboard, mockup 3's pipeline, and a better vertical funnel.

**Trade-offs:** ~13 minutes of agent time. Mockups have dead tabs, and their figures are examples. The chosen mockup becomes the reference the Test stage compares against.

### Question the plan

**Shape:** Before approving the plan, ask pointed questions even where you aren't the expert:
- risk and breakage: what could this break, which step is riskiest, what did you decide against?
- **reverse traceability**: spec ID → phase → test;
- structure: is it a good foundation, without over-engineering?
- "justify this in non-technical terms, with evidence".

Revise until another engineer could build from the plan alone.

**When to use:** Every plan. The instructor calls this "the new engineering": the minutes where the engineer adds the most value.

**Course example (W1 D3):** The traceability question exposed a hand-wavy script, phases out of order and requirements no test covered. The structure question separated CRM code from shared plumbing.

**Trade-offs:** Your judgment decides how deep to go. You're the boss asking tough questions, not the person reading every line.

### The agent proves its own work

**Shape:**
1. One command (`npm test`) runs every test layer and fails if any test fails. It goes in AGENTS.md so the agent always uses it.
2. The agent starts the app and uses Playwright to compare it with the chosen mockup, fixing anything material, and shows screenshots side by side.
3. The human runs the command, uses the app, and checks the intent's success criteria.

**When to use:** The Test stage, and the end of every build phase.

**Course example (W1 D3):** 657 tests in 1 min 17 s. The visual comparison fixed component widths at two window sizes.

**Trade-offs:** Give the agent a measurable goal and it's relentless. The same tenacity sends it down rabbit holes: the speed-up took ~1.5 h, partly because it took a Wi-Fi glitch for a bug. Watch it, and correct it early.

### Review against a written policy, until clear

**Shape:** The human writes `docs/REVIEW.md`: separate passes for bugs, security, and conformance to the spec and plan; what counts as Important; at most five nits. Then `/clear` and "review this branch against main with REVIEW.md, report only". Record the findings, fix them, extend the tests to similar cases, and review again until nothing Important is left.

How to write the policy: [doc_pattern/review_pattern.md](doc_pattern/review_pattern.md).

**When to use:** The Deploy stage, before every merge.

**Course example (W1 D3):** Three rounds. The first found a security issue, real bugs and five nits worth fixing.

**Trade-offs:** Each round costs agent time, and one fix round included an hour-long sidetrack. This isn't a code-quality review; that harness comes in W1 D4.

### Model by stage

**Shape:** A higher-end model (Opus class) for Plan and Design, where reasoning about intent and requirements matters most. A cheaper one (Sonnet class) for most of the Build.

**When to use:** When plan quota or cost matters.

**Course example (W1 D3):** Stated as the norm; the instructor didn't show switching.

**Trade-offs:** Depends on your plan and budget.

### Context file as an index (progressive disclosure)

**Shape**
1. A short `AGENTS.md` (or `CLAUDE.md`) at the repo root, loaded at every start and after every compaction.
2. It says what the project is and **where to find things**: one line per doc (`docs/intent.md`, `docs/TECH_STACK.md`, `docs/STATUS.md`).
3. The agent reads a linked doc only when its current task needs it. Linked docs can link further, forming a hierarchy.
4. Only what must always apply (e.g. coding standards) is imported with `@path`.

How to write the file itself: [doc_pattern/agents_md_pattern.md](doc_pattern/agents_md_pattern.md).

**When to use:** Every repo an agent works in.

**Course example (W1 D2):** Accountable's AGENTS.md points to its docs and tells the agent to update STATUS when it finishes a piece of work.

**Trade-offs:** The agent may not open a doc it needed; tune the pointer wording when that happens. Imports are reliable but cost context in every session.

### Skills for on-demand know-how

**Shape:** Move a doc the agent needs only sometimes into `.claude/skills/<name>/SKILL.md`, with a `description` saying *when* to use it. Remove the old doc and its AGENTS.md pointer. Scripts and extra files go in the same folder and are referenced from the body.

How to write one: [doc_pattern/skill_pattern.md](doc_pattern/skill_pattern.md).

**When to use:** Project-specific abilities (brand, conventions for one subsystem) that you want as a `/command` too, or that you want to switch on and off by scope.

**Course example (W1 D2):** `docs/BRAND.md` became the `brand` skill: ~20 tokens in context until UI work comes up.

**Trade-offs:** Functionally the same as an AGENTS.md pointer; the gain is harness convenience. Skills, plugins and their file layouts differ between agents.

### Permissions as mode + rules

**Shape:** Run in **Auto** mode and let the classifier model handle routine approvals. Layer explicit rules on top: **deny** for things that must never happen (read `.env`), **ask** for outward or irreversible actions (`git push *`), narrow **allow** for safe frequent commands (`npm test`). Keep Bypass for containers and VMs.

**When to use:** Default for day-to-day work with a strong model.

**Course example (W1 D2):** Three rules added to Accountable's project `settings.json` with `/permissions`.

**Trade-offs:** Manual mode looks safer but causes decision fatigue. Auto relies on a classifier; deny rules are the hard guarantee. Broad allow rules are not honoured in Auto. Harness engineering (W1 D4) builds on this.

### Proactive context compaction

**Shape:** Watch context usage (status line or `/context`). Around a third to a half full, run `/compact`. When switching tasks, `/clear`. AGENTS.md and skill frontmatter reload automatically afterwards.

**When to use:** Long sessions; before starting a new piece of work.

**Course example (W1 D2):** The instructor compacts at ~30% of a 1M-token window.

**Trade-offs:** A poor compaction can drop details (amnesia). Waiting for automatic compaction lets context rot build up first.

---

## Part 2 — Team patterns

### Share agent setup through project scope

**Shape:** Everything the team should share goes in the repo at **project** scope: `AGENTS.md`, `.claude/settings.json` (permissions, enabled plugins), `.mcp.json` (MCP servers), `.claude/skills/`. Personal choices stay in **local** (`settings.local.json`, gitignored) or **user** (`~/.claude/`) scope. IT-enforced rules sit in **managed** scope above everything.

**When to use:** From the first teammate onward. It's the first step from level 2 (individual) to level 3 (team with shared practice).

**Course example (W1 D2):** Permissions, the Playwright MCP server, the brand skill and the `frontend-design` plugin were all added at project scope. Each person who clones is asked once to approve the MCP server; that answer stays local.

**Trade-offs:** Project scope is visible to everyone and must suit everyone; a too-strict shared rule blocks people, so keep personal preferences out. File names and plugin formats differ between agents.

### The human passes the production gate

**Shape:** The agent may review, fix, test and prepare everything up to the merge. The accountable human runs the final checks, merges and raises the PR. In Maintain, the agent can diagnose, open a PR or follow a runbook, but a notified human decides whether it's fixed now or scheduled.

**When to use:** Every merge to the main branch and every production change.

**Course example (W1 D3):** The handbook says *"the agent may act up to the production gate but cannot pass it."* The instructor ran `git checkout main` → `git merge mvp` → `git branch -d mvp` himself.

**Trade-offs:** The human becomes the bottleneck at the gate. The rest of the course is about keeping that from turning you into a full-time code reviewer.

### Share documents by fork and pull request

**Shape:** Fork the course repo, add the fork as a second remote, push your branch there, and open a PR that adds your documents to a shared folder (`community_contributions/<you>/`) with a README pointing to your fork.

**When to use:** Sharing work across a community or between teams without giving write access.

**Course example (W1 D3):** Five files: intent, spec, plan, REVIEW, README. The agent follows `course/for_agents/AGENT_GIT_GUIDE.md`, and you approve the push.

**Trade-offs:** Needs some git understanding, but the agent can explain and run each step.

### Company plugin marketplace

**Shape:** Publish a marketplace of approved plugins (skills, MCP servers, subagents, hooks) so teams install vetted bundles from one place.

**When to use:** Governance across many teams.

**Course example:** Mentioned in W1 D2, not built.

**Trade-offs:** Not covered yet.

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

Within a level: use **staged intent → spec → plan → build** whenever the result matters more than speed to a first demo. In a repo, run it as the **six-stage SDLC on a branch**.

Where the human adds the most in the six stages:

| Stage | Pattern |
|---|---|
| Plan | Intent interview: override defaults where you disagree |
| Design | Three mockups: choose or combine |
| Build | Question the plan, including reverse traceability |
| Test | The agent proves its own work; you check the success criteria |
| Deploy | Review against your policy until clear; you merge |

Giving the agent knowledge or abilities, lightest first:

| Need | Pattern |
|---|---|
| Always-on rules | A line in AGENTS.md (or `@` import for a whole file) |
| Knowledge needed sometimes | Pointer in AGENTS.md, or a skill if you want a `/command` and scoping |
| A capability the agent lacks (browser, database, service) | MCP server |
| A set of the above, installed together across a team | Plugin |
