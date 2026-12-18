# Frameworks, Tools & Services

## At a glance

| Tool | What it is | Used for in the course | First seen |
|---|---|---|---|
| **claude.ai** | Anthropic's chat app (free and paid plans) | Fast prototypes from a one-paragraph intent; an ad hoc intent → spec → plan → build | W1 D1 |
| **Claude artifacts** | Runnable apps or pages that claude.ai builds and hosts | Viewing the prototype on desktop and phone | W1 D1 |
| **Claude Code** | Anthropic's coding agent (CLI, IDE, desktop, web) | The instructor's agent, run in the VS Code terminal | W1 D1 (named), W1 D2 |
| **Codex** | OpenAI's coding agent | Supported alternative | W1 D1 (named), W1 D2 |
| **GitHub Copilot** | GitHub's coding agent; many models | Supported alternative; most requested in job postings | W1 D1 (named), W1 D2 |
| **Cursor** | AI code editor and agent; own models plus others | Supported alternative | W1 D1 (named), W1 D2 |
| **OpenCode** | Open-source coding agent; almost any model | Free or cheap route (OpenCode Zen, OpenCode Go) | W1 D2 |
| **Pi** | Open-source, minimal CLI coding agent; almost any model | Free or cheap route (with OpenRouter) | W1 D2 |
| **VS Code** | Code editor | Browse files; run the agent in its terminal; read the agent's changes in Source Control | W1 D2, W1 D3 |
| **git, Node, uv** | Version control; JS runtime; Python package manager | Required setup | W1 D2 |
| **MCP** | Model Context Protocol: standard for plugging tools into agents | Adding Playwright to the agent | W1 D2 |
| **Playwright MCP** | Microsoft's MCP server for driving Chrome | Lets the agent test its own UI work in a browser; screenshots mockups and compares the app with them | W1 D2, W1 D3 |
| **Playwright Test, Vitest, pytest** | End-to-end, frontend unit and Python unit test runners | The three test layers behind Accountable's `npm test` | W1 D3 |
| **git branching + GitHub forks and PRs** | Branch per change, merge, fork, second remote, pull request | The `mvp` branch; sharing documents to `community_contributions` | W1 D3 |
| **Claude Design** | Anthropic's design product | Named by the Anthropic handbook for the Design stage; not used in the course | W1 D3 (named) |
| **Skills** | `SKILL.md` files loaded on demand | Accountable's brand skill | W1 D2 |
| **Plugins** | Bundles of skills, MCP servers, subagents, hooks | `frontend-design` from Anthropic's marketplace | W1 D2 |
| **skills.sh** | Vercel's public skills marketplace (`npx skills`) | Installing published skills | W1 D2 |
| **Artificial Analysis** | Model comparison site (intelligence, speed, cost) | Choosing a model | W1 D2 |
| **OpenAI API, AWS Bedrock, OpenRouter** | Inference APIs (OpenRouter routes to other providers) | Examples of the "software" layer | W1 D2 |
| **Jira** | Atlassian work tracker | Level-4 example: a ticket assigned to an agent, which raises a PR | W1 D1 (named) |
| **Claude Code hooks** | Scripts Claude Code runs on events (`Stop`, `PreToolUse`) | Run the quick check before the agent ends a turn; block `.env` edits | W1 D4 |
| **Formatters and linters** (Prettier, ESLint, Ruff) | Code style and likely-bug checks | `npm run check`; complexity capped at 15 | W1 D4 |
| **Type checkers** (tsc, ty) | Static type checks for TypeScript and Python | `npm run check` | W1 D4 |
| **gitleaks** | Secret scanner for code and git history | Pre-commit and CI; the make-it-fail test | W1 D4 |
| **lefthook** | Git hooks manager (`lefthook.yml`) | The pre-commit hook | W1 D4 |
| **GitHub Actions** | GitHub's CI service | One `check` job on every push; the final safety net | W1 D4 |

---

## claude.ai

**What it is:** Anthropic's chat interface. Any model works; the course demo used Sonnet 5.5 on the free plan.

**For:** Turning a short intent into a working prototype, and practicing staged prompting (spec, then plan, then build) without any setup.

**Key usage**
- **Shift-Enter** adds a line in the prompt box without sending.
- Ask it to build "as an artifact" to get a runnable app.
- Gate the build with "Do not start development yet. First write a detailed spec and get my OK."

**Gotchas**
- One-shot results look complete but can quietly miss requirements. Staging surfaces them.

## Claude artifacts

**What it is:** The app or page claude.ai produces, which runs inside the chat and can be opened on its own.

**Key usage:** Use the artifact's dropdown → copy link → open it on another device.

**Gotchas**
- On the free plan the link isn't public. Log in with the same account on the other device.

## Coding agents in general

**What they are:** An LLM in a harness optimized for writing code: tools (read/write files, run commands), a loop, and a goal. Picking one means picking a **harness** and a **model** (W1 D2).

| Harness | Model family | Surfaces |
|---|---|---|
| Claude Code | Anthropic Claude | CLI, IDE, desktop, web |
| Codex | OpenAI | All four |
| GitHub Copilot | Many | All four (CLI sometimes disabled by enterprises) |
| Cursor | Own (Grok) + others | All four |
| OpenCode | Almost any | Most |
| Pi | Almost any | CLI only |

**Shared conventions:** `/` lists commands; `/model`, `/compact`, `/skills`, `/mcp` exist almost everywhere (full mapping in [Week1/tools_and_commands.md](Week1/tools_and_commands.md)). All read markdown and an `AGENTS.md` in the repo root. Each has a project config folder (`.claude/`, `.codex/`, …) and a home config folder.

**Job-market signal (W1 D1, instructor's analysis):** Of postings that name a tool, the most requested are Copilot, Claude Code and Cursor, then Codex.

## Claude Code

**What it is:** Anthropic's coding agent. Started as a terminal side project by Boris Cherny; its CLI success made every vendor ship one. Needs Pro ($20/month) or higher, or API credits. No free route.

**For:** The course's reference agent, run in the VS Code terminal so files are visible alongside.

**Key commands:** `claude`, `/login`, `/model`, `/effort`, `/context`, `/compact`, `/clear`, `/usage`, `/memory`, `/permissions`, `/mcp`, `/skills`, `/plugin`, `/statusline`, Shift+Tab for modes, Ctrl+C twice to quit. Full list: [Week1/tools_and_commands.md](Week1/tools_and_commands.md).

**Config**
- **Instructions:** `CLAUDE.md` in the repo, else `AGENTS.md` (from v2.1.277). Personal: `~/.claude/CLAUDE.md`. Both are loaded and merged.
- **Settings:** `.claude/settings.json` (project), `.claude/settings.local.json` (local, gitignored), `~/.claude/settings.json` (user), managed (IT). Precedence managed > local > project > user; lists merge.
- **Permission modes:** Auto (default; a background model decides what needs approval), Manual, Accept edits, Plan, and Bypass (only with a launch flag). Rules: deny → ask → allow; deny applies in every mode; Auto sets aside broad allow rules that would let the agent run any code.
- **MCP:** `.mcp.json` for project servers; approval of each project server is stored per person in `settings.local.json`. Uses MCP tool search (tool names load up front, definitions on demand) rather than Code Mode.
- **Auto memory:** saves its own notes across sessions. The instructor turns it off via `/memory`.

**In the SDLC (W1 D3)**
- Asked to interview you, it asks multiple-choice questions in tabs, recommended answer first. Arrow keys and Enter select, and you can type your own answer.
- When it finishes a stage, it suggests the commit (Tab fills in the message).
- The instructor stays in auto mode rather than plan mode for planning. He names the file to write, and plan mode would write into `.claude/` instead of the repo.
- `/compact` between related steps (spec → mockups), `/clear` before the build and before each review.
- A usage limit can stop a long build. Wait for the reset and carry on in the same session.

**Harness features (W1 D4)**
- **Hooks** in `.claude/settings.json`: see [Claude Code hooks](#claude-code-hooks).
- `/resume` reopens an earlier conversation with its context. `/remote-control` lets you drive the session from the Claude phone app.
- **Dynamic workflows:** start a prompt with "Use a dynamic workflow to" and Claude Code splits the work across several agents it organizes itself. Good for independent work (repo-wide lint and test fixes: seven fixer agents in parallel); not for a feature that must be consistent. Uses more of your plan's limits.

**Gotchas**
- A repo `CLAUDE.md` hides `AGENTS.md`. Keep only one, or make CLAUDE.md contain `@AGENTS.md`.
- At the "new MCP server" prompt, Enter selects *Continue without*.
- Restart after adding MCP servers or skills.

## OpenCode and Pi

**OpenCode:** open-source agent; `/connect` picks a provider (its own free and cheap models via OpenCode Zen, the OpenCode Go subscription, or providers such as OpenAI). Code Mode on by default for MCP.
**Pi:** lightweight, unopinionated, CLI only; pair with OpenRouter for free or cheap models; plugins via `pi install`. Code Mode on for MCP.
**Gotcha:** free models mean rate limits and more retries; budget patience.

## MCP (Model Context Protocol)

**What it is:** A standard way to connect tools written by someone else to any agent (coding agents, claude.ai, ChatGPT, your own agents). Its impact comes from adoption, not technical novelty.

**Key usage (Claude Code):** `claude mcp add -s project <name> -- <launch command>` writes `.mcp.json`. Without `-s project` the server goes to `~/.claude.json`, private to you. `/mcp` lists servers and their tools.

**Gotchas**
- MCP results are a prompt-injection route (W1 D2 frustration #8; security later in the course).
- Tool definitions take context; agents differ in how they save it (tool search, Code Mode).

## Playwright MCP

**What it is:** Microsoft's MCP server (`npx @playwright/mcp@latest`) giving an agent ~25 tools to drive Chrome: navigate, fill forms, press keys, type, go back, screenshot.
**For:** Letting the agent check and test the UI it builds. In W1 D3: screenshots of each HTML mockup, then a side-by-side comparison of the running app with the chosen mockup at two window sizes.
**Gotcha:** Needs Chrome installed. A browser window visibly opens while the agent works; that's expected.

## Skills

**What it is:** A folder `.claude/skills/<name>/` with a `SKILL.md`: YAML frontmatter (`name`, `description`) always in context; the body, and any files or scripts it references, read only when the description says it's relevant.
**For:** Project-specific know-how loaded on demand (e.g. a brand guide). Each skill also becomes a `/name` command, can be switched on and off, and can live at user or project scope.
**Gotcha:** Functionally the same as an AGENTS.md line pointing to a doc; the gain is harness convenience, not new capability.

## Plugins

**What it is:** A bundle of skills, MCP servers, subagents and hooks, installed from a **marketplace**. Not a cross-agent standard. Anthropic's official marketplace is built into Claude Code; companies can run their own with approved plugins.
**Key usage:** `/plugin` → Discover → install at user or project scope. Project installs are recorded in `.claude/settings.json` (`enabledPlugins`).
**Example:** `frontend-design` (Anthropic): improves UI work.

## Artificial Analysis

**What it is:** artificialanalysis.ai, comparing models on a blended intelligence index, speed and price.
**Key chart:** intelligence vs cost (log scale) with the Pareto front.
**Gotcha:** The index is one company's blend, and benchmarks can be gamed. Test candidates on your own task.

## Inference providers

**OpenAI API / platform**, **AWS Bedrock** (run inference) and **OpenRouter** (one API that routes to other providers). Priced per million input, cached input and output tokens.

## Test runners (Accountable)

**What they are:** **Playwright Test** (`@playwright/test`, end-to-end tests in a real Chrome; it starts the app itself), **Vitest** (frontend unit tests) and **pytest** (backend unit tests, run with uv).
**For:** The Test stage. One root command, `npm test`, runs every layer and fails if any test fails. It's recorded in AGENTS.md so the agent always uses it. From W1 D4 it runs inside `npm run check` with an 80% unit coverage floor; `check:quick` leaves out Playwright.
**Gotchas**
- The tests must use their own database. The plan's top risk was tests wiping real data.
- Parallel end-to-end workers can take the CPU to 100%. The instructor's 657 tests took 1 min 17 s after a speed-up, and 4 min before it.

## git branching, forks and pull requests

**What it is:** git's branch → commit → merge cycle, plus GitHub forks (your own copy of a repo) and pull requests (proposing your changes back).
**Key usage:** `git checkout -b mvp` · stage commits · `git log --oneline -7` · `git checkout main` · `git merge mvp` · `git branch -d mvp`. To share: **Fork** on github.com, `git remote add fork https://github.com/<username>/accountable.git`, push, open a PR. Full list: [Week1/tools_and_commands.md](Week1/tools_and_commands.md).
**Gotchas**
- The course repo includes agent-readable git guidance (`course/for_agents/AGENT_GIT_GUIDE.md`). Ask the agent to explain or run any step, but approve pushes yourself.
- Only delete a branch after it's merged.

## Claude Design

**What it is:** Anthropic's design product, which the AI-Native SDLC handbook uses for the Design stage.
**In the course:** Not used, so that the course works with any coding agent. Mockups are made by the coding agent as HTML instead.

## Claude Code hooks

**What it is:** Scripts Claude Code runs automatically when an event happens, configured under `hooks` in `.claude/settings.json` (project scope, so the team shares them). Other coding agents have similar features; the course prompt asks the agent to say if it doesn't support one.
**For:** Putting checks *into* the agent's loop, so they always run rather than when asked (W1 D4).

| Event | Accountable's use |
|---|---|
| `Stop` (agent about to end its turn) | Run `npm run check:quick`; on failure, block the stop and send the output back to the agent. Blocks **once**, then lets it stop |
| `PreToolUse` (before a tool call), matched on Edit, Write, NotebookEdit, Bash, PowerShell | A script blocks any call that would edit `.env` |

**Gotchas**
- A hook that blocks every time can loop forever on a failure the agent can't fix; build in an escape hatch.
- After the one block, the agent may stop with checks still failing. CI is the net.
- "Hook" also means a git hook (below). Same word, different tool.
- You can ask the agent to write them; the docs explain the format if you write one yourself.

## Formatters, linters and type checkers

**What they are:**

| Tool | Side | Job |
|---|---|---|
| **Prettier** | Frontend | Formats JS/TS to one style |
| **ESLint** | Frontend | Lints: recommended TypeScript, React Hooks and accessibility rules; `complexity` rule |
| **Ruff** (Astral, makers of uv) | Backend | `ruff format` (Black-like formatter) and `ruff check` (linter; rule C901 for complexity) |
| **tsc** | Frontend | TypeScript compiler, type checks |
| **ty** (Astral) | Backend | New, fast Python type checker; in beta at the time of the course |

**For:** The enforced-standards part of the harness. All of them run inside `npm run check`, alongside the tests with an 80% coverage floor and a cyclomatic complexity limit of 15 per function. All are highly configurable; the course uses the defaults.
**Gotchas**
- Agents fix violations tenaciously, but the easy way to pass is to weaken a rule. Tell them not to, and ask first.
- Version clashes can force separate installs: on your build, typescript-eslint needed TypeScript 6 while `tsc` was TypeScript 7, so ESLint has its own package.

## gitleaks

**What it is:** A scanner that looks for secrets (API keys, tokens) in files and git history. It flags strings matching known key formats, or generic keys with high entropy (randomness).
**Install:** `brew install gitleaks` (Mac) · `winget install -e --id Gitleaks.Gitleaks` (Windows).
**For:** The security practice: runs in the pre-commit hook and first in CI, allowing the git-ignored `.env`.
**Gotchas**
- A fake key with too little randomness isn't flagged; the instructor's scored entropy 3.65 and was caught.
- Pre-commit can be skipped with `--no-verify`; CI is what makes it unavoidable.
- The same approach works for any project-specific control, such as "no personal data in code".

## lefthook

**What it is:** A git hooks manager configured in `lefthook.yml`. `npm install` sets it up through the `prepare` script.
**For:** The pre-commit hook: format the staged files and re-stage them, then lint, types and gitleaks. No tests, so it takes seconds.
**Gotcha:** `git commit --no-verify` (or `LEFTHOOK=0`) skips it.

## GitHub Actions

**What it is:** GitHub's CI service. Workflows are YAML files in `.github/workflows/`.
**For:** `ci.yml`: one `check` job on every push to any branch. gitleaks first, then Node and uv, then `npm run check` with the runner's Google Chrome; upload the Playwright report on failure; no secrets. Watch runs in the repo's **Actions** tab.
**Gotchas**
- Workflows may be disabled on a fork until you enable them in the Actions tab.
- The push succeeds whatever CI says. CI reports afterwards; with local merges, check it's green before you merge.
- GitHub runs Linux: it can fail on something your machine doesn't show.
- A private repo ran the end-to-end tests on one worker (~15 min). `astral-sh/setup-uv` has no major-version tags, so pin a full version.
