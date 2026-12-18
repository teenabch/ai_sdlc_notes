# Accountable — Project View

A product built across both weeks and finished as the capstone. It starts as a CRM and grows into a complete **business operating system**, including ERP. Each student builds their own version for a business area of their choice. The name means both an account-management business OS and the principle that a human stays accountable for the product.

## Current state

| Aspect | State |
|---|---|
| Domain | Undecided. The MVP is a generic one-person sales CRM: the same product as the instructor's, taken in a different direction (see [Day3_summary.md §11](Week1/Day3_summary.md#11-your-build)) |
| Repo | A clone of `github.com/ed-donner/accountable` in `~/projects/accountable`, with your fork as the `fork` remote (CI runs there). Instructor checkpoints are branches (`week1day2-end`, `week1day3-end`, `week1day4-end`) |
| Product | **MVP built (W1 D3)** and reviewed, with the fixes made. **Dark mode added (W1 D4)**: a sidebar toggle, remembered in the browser, every colour a token. Five sections: dashboard, organizations, contacts, deals, pipeline |
| Harness | **Built (W1 D4):** living spec and change folders, STANDARDS.md, `npm run check`, lefthook pre-commit, Claude Code `Stop` and `PreToolUse` hooks, GitHub Actions CI, IMPROVE.md (run once, on dark mode) |
| Documents | Living: `docs/spec.md`, `STATUS.md`, `STANDARDS.md`, `REVIEW.md`, `IMPROVE.md`, `TECH_STACK.md`, `mockups/`. Per change: `docs/changes/mvp/` and `docs/changes/dark-mode/` (intent, plan, screenshots). Your copies: [plan_3/](Week1/lecture_code/plan_3/) (W1 D3), [plan_4/](Week1/lecture_code/plan_4/) (W1 D4). How to write each: [doc_pattern/](doc_pattern/README.md) |
| Verified | `npm run check` passes in full: vitest 382, pytest 349, Playwright 123; frontend coverage 97%, backend 98%. Light mode proven pixel-identical through the dark-mode change. CI green |
| Platforms | Built and tested on Linux (WSL); first run on Windows checked and fine; Mac untried |
| Not yet verified | First run on Mac; owner check of the dark screenshots and native pickers; Maintain for dark mode (Ideas for later) |
| Coding agent | Claude Code in the VS Code terminal (the course supports any agent) |

**Architecture (from `TECH_STACK.md` and your plan):**

| Layer | Choice |
|---|---|
| Frontend | `frontend/`: Node 24+ (26 recommended), TypeScript, React, Vite, as an npm workspace. Libraries: TanStack Query and Table, Recharts, `@dnd-kit/core` (no `sortable`), Tailwind |
| Backend | `backend/`: Python 3.12 with uv, FastAPI, listening on `127.0.0.1` only |
| Data | One local SQLite file, `data/accountable.db`, via SQLAlchemy Core (no raw SQL); Alembic migrations run at startup; sample data seeded on a new database |
| Code layout | `crm/` holds everything specific to the sales CRM, on both sides; a later business area gets a folder beside it. Shared plumbing (db, deps, components, lib) never imports `crm/`. No service, repository or base-class layers |
| Commands | Root `package.json`: `npm run dev`, `npm test`, `npm run seed`, `npm run empty` (both data commands ask first; `--yes` skips), `npm run check`, `npm run check:quick`, `npm run format` |
| Quality gates | Prettier, ESLint (own package in `tools/eslint/`: typescript-eslint needs TypeScript 6, `tsc` is TypeScript 7), ruff format and check, complexity ≤ 15, tsc, ty, gitleaks, ≥ 80% coverage, and a `plan files` step (`scripts/plan-files.mjs`) |
| Theme | Every colour a token in `styles.css`; dark values in one `[data-theme='dark']` block; an inline script in `index.html` applies the saved mode before the page draws; `styles.test.ts` fails if any other file names a colour |
| Tests | Vitest, pytest, Playwright Test with installed Chrome, on a database of their own and separate ports |
| Later | Supabase for sign-in and the database; deploy to Render |

**Product rules worth remembering (your intent):**
- Six stages: New 5%, Qualified 20%, Proposal 40%, Negotiation 70%, Won 100%, Lost 0%. A deal takes its new stage's probability when it moves.
- Moving a deal to Won or Lost sets its close date to today. On Won, its main contact becomes a customer, and doesn't change back.
- Deleting an organization or contact keeps its deals and contacts, with a blank link ("None"). Activities go with their contact or deal.
- A contact's organization and a deal's main contact are optional; a deal's organization is required. (The instructor made organization required everywhere.)
- Timelines: a contact's timeline includes activity on deals where they're the main contact. An organization's timeline combines its contacts and deals.

**Repo layout and agent setup:**

| Piece | What it is | Scope |
|---|---|---|
| `AGENTS.md` | Short index: spec first, then the current change folder; `npm run check`; STANDARDS.md; IMPROVE.md at Deploy; the owner makes every commit and push; done means Proof tests exist and the spec matches the code | Project |
| `docs/` | The SDLC documents above; the agent updates STATUS.md after each piece of work | Project |
| `.claude/settings.json` | Permissions: allow `Bash(npm test)`, ask `Bash(git push *)`, deny `Read(./.env)`; `enabledPlugins`: `frontend-design`; hooks: `Stop` → `scripts/agent-check-on-stop.mjs`, `PreToolUse` → `scripts/agent-guard-env.mjs` | Project |
| `lefthook.yml` | Pre-commit: format staged files, then ESLint, ruff check, tsc, ty, gitleaks (~2 s); installed by `npm install` | Project |
| `.github/workflows/ci.yml` | One `check` job on every push: gitleaks over full history, then `npm run check`; uploads Playwright artifacts on failure | Project |
| `.claude/settings.local.json` | Your approval of the Playwright MCP server | Local (gitignored) |
| `.mcp.json` | Playwright MCP server | Project |
| `.claude/skills/brand/SKILL.md` | Fonts, colors, tone; takes priority over general design guidance | Project |
| `course/` | Course material: `coding_agents/`, `instructions/`, `for_agents/AGENT_GIT_GUIDE.md` | Course material |

## Key decisions

| Decision | Reasoning | Day |
|---|---|---|
| Each student builds their own business OS, not the instructor's | The deliverable meets your own needs and intent, and you can publish it as your own | W1 D1 |
| Build incrementally throughout the course | Leaves time for a large final deliverable | W1 D1 |
| A human stays accountable for the product | The course's central principle | W1 D1 |
| AGENTS.md, not CLAUDE.md, in the repo | Every coding agent reads the same file | W1 D2 |
| Agent setup at project scope | The whole team gets the same setup when they clone | W1 D2 |
| Brand guide as a skill | Loaded only for UI work; also available as `/brand` | W1 D2 |
| Playwright MCP from the start | The agent can drive a browser to check its own UI | W1 D2 |
| One branch per major change, one commit per stage, human merges | The git log shows the SDLC stages; the human passes the production gate | W1 D3 |
| Tech stack fixed at a high level in `TECH_STACK.md` | Keeps every student on the same path; detailed choices stay with the spec | W1 D3 |
| Runs locally, offline after the first run, fonts bundled from npm | One person on their own computer; nothing sent anywhere | W1 D3 |
| Migrations from day one | Real data goes in at once, so a schema change must never need a reset | W1 D3 |
| `crm/` area per business domain | Leaves room for the Business OS without extra abstraction layers | W1 D3 |
| Light mode, laptop and desktop only; no sign-in, AI features or import and export in the MVP | Scope held to the everyday CRM essentials | W1 D3 |
| Living spec; intent and plan per change in `docs/changes/<branch>/` | The repo has to work for many changes and many people | W1 D4 |
| One check command at four points (by hand, Stop hook, pre-commit, CI) | Standards enforced by the harness, with CI as the net nobody can skip | W1 D4 |
| 80% coverage floor and complexity ≤ 15, no rule weakened | Strict rules cost agents nothing | W1 D4 |
| Dark mode: toggle at the foot of the sidebar, remembered in local storage, not the database | On every page without changing the top bar; seed and empty don't touch it (instructor: top bar) | W1 D4 |
| Dark surfaces exactly as the brand skill says; only Negotiation lifted in dark mode | Stay on brand; Midnight disappears on black (instructor: strayed from the brand for clarity) | W1 D4 |
| Pre-existing light-mode contrast shortfalls left for the owner | The intent said light mode mustn't change | W1 D4 |
| A check that every changed file is named in the plan | IMPROVE.md's first run; it found a file the review missed | W1 D4 |

## Open gaps

| Gap | Action |
|---|---|
| Choose the business domain | 🔴 Decide before the next intent; the MVP is the generic CRM |
| Owner check of the MVP | 🔴 Use it against the intent's success criteria, give it to a newcomer with no instructions (criterion 8), and add Ideas for later to STATUS.md |
| First run on Mac | Windows and Linux are fine; Mac untried |
| Three light-mode contrast shortfalls (Lead chip 3.83:1, late close date 4.00:1, checkbox edges 2.18:1) | 🔴 Owner decides whether to fix them, which changes light mode |
| Dark screenshots and native pickers | Owner checks the revenue line, money labels near the fill top, the Sea Mist glow, date pickers and select lists |
| Maintain for dark mode | Use the app in both modes, add Ideas for later, commit |
| Sign-in, several users, who-did-what | Deferred to a later intent (Supabase) |
| Deploy beyond one computer | Later (Render) |
| No undo for an accidental drop on Won | Declined for the MVP; possible idea for later |
| Share your documents | Fork, then a PR to `community_contributions` (optional) |
