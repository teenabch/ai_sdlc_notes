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

Within a level: use **staged intent → spec → plan → build** whenever the result matters more than speed to a first demo.

Giving the agent knowledge or abilities, lightest first:

| Need | Pattern |
|---|---|
| Always-on rules | A line in AGENTS.md (or `@` import for a whole file) |
| Knowledge needed sometimes | Pointer in AGENTS.md, or a skill if you want a `/command` and scoping |
| A capability the agent lacks (browser, database, service) | MCP server |
| A set of the above, installed together across a team | Plugin |
