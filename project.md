# Accountable — Project View

A product built across both weeks and finished as the capstone. It starts as a CRM and grows into a complete **business operating system**. Each student builds their own version for a business area of their choice. The name means both an account-management business OS and the principle that a human stays accountable for the product.

## Current state

| Aspect | State |
|---|---|
| Domain | Undecided |
| Repo | A clone of `github.com/ed-donner/accountable` in `~/projects/accountable`. Instructor checkpoints are branches (e.g. `week1day2-end`) |
| Starting point | A sales pipeline tracker like the W1 D1 prototype; the repo's `docs/intent.md` holds an intent written as from a business sponsor |
| Tech stack | Described in the repo's `docs/TECH_STACK.md` (not yet covered in a lecture). Node (`npm test`) is assumed by the permission rules |
| Intent / spec / plan | The course intent is in `docs/intent.md`. Your own intent, spec and plan not yet written. Use [doc_pattern/](doc_pattern/README.md), and record what you learn in each file's "From my own use" section |
| Coding agent | Claude Code in the VS Code terminal (the course supports any agent) |

**Repo layout and agent setup:**

| Piece | What it is | Scope |
|---|---|---|
| `AGENTS.md` | Short index: what's being built, tech stack, look, status; points to `docs/` and `course/for_agents` | Project |
| `docs/intent.md`, `TECH_STACK.md`, `STATUS.md` | Read by the agent on demand; agent updates STATUS after each piece of work | Project |
| `.claude/settings.json` | Permissions: allow `Bash(npm test)`, ask `Bash(git push *)`, deny `Read(./.env)`; `enabledPlugins`: `frontend-design` | Project |
| `.claude/settings.local.json` | Your approval of the Playwright MCP server | Local (gitignored) |
| `.mcp.json` | Playwright MCP server (browser automation for checking UI work) | Project |
| `.claude/skills/brand/SKILL.md` | Fonts, colours, tone; replaces `docs/BRAND.md` | Project |
| `course/coding_agents/` | Per-agent setup and feature guides | Course material |

**Reference prototype (W1 D1, claude.ai artifact):** deals with company, contact, value ($) and stage; a Kanban view with one column per stage and pipeline totals; deals move between stages; Add Deal with a stage selector; Won/Lost actions; reset to sample data; a mobile layout with no horizontal scroll. This is a throwaway, not the project codebase.

## Key decisions

| Decision | Reasoning | Day |
|---|---|---|
| Each student builds their own business OS, not the instructor's | The deliverable meets your own needs and intent, and you can publish it as your own | W1 D1 |
| Build incrementally throughout the course, not only at the end | Leaves time for a large final deliverable | W1 D1 |
| A human stays accountable for the product | The course's central principle | W1 D1 |
| AGENTS.md, not CLAUDE.md, in the repo | Every coding agent reads the same file | W1 D2 |
| Agent setup (permissions, MCP, skills, plugins) at project scope | The whole team gets the same setup when they clone | W1 D2 |
| Brand guide as a skill, not a doc | Loaded only for UI work; also available as `/brand` | W1 D2 |
| Playwright MCP from the start | The agent can drive a browser to check its own UI | W1 D2 |

## Open gaps

| Gap | Action |
|---|---|
| Choose the business domain | 🔴 Decide before the build starts |
| Tech stack and architecture | Read `docs/TECH_STACK.md`; wait for course coverage |
| Own intent for the chosen domain | Write once the domain is chosen, against `docs/intent.md` as the course example |
