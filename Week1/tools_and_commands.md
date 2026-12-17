# Week 1 — Tools & Commands

## Environment setup (W1 D2)

| Check / action | Command |
|---|---|
| Open VS Code terminal | View → Terminal, or `Ctrl+backtick` |
| New VS Code window | `Ctrl+Shift+N` / `Cmd+Shift+N` |
| Versions | `git --version` · `node --version` · `uv --version` |
| Go home / where am I | `cd ~` · `pwd` (PowerShell: `$HOME`) |
| Projects folder | `mkdir projects` · `cd projects` |
| Clone the course repo | `git clone https://github.com/ed-donner/accountable` |
| Show hidden folders | Mac Finder: `Cmd+Shift+.` · Windows Explorer: View → Show → Hidden items |
| Preview markdown | Right-click file → Open Preview |
| Save (clears the white dot) | `Ctrl+S` / `Cmd+S` |
| Commit the day's work | `git add .` · `git commit -m "Day 2 setup"` |
| Catch up to the instructor | `git checkout week1day2-end` |

## Claude Code — install and launch

| Action | Command |
|---|---|
| Install (Mac) | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Install (Windows) | `irm https://claude.ai/install.ps1 \| iex` |
| Start / sign in | `claude` · `/login` |
| Quit | `Ctrl+C` twice |
| Start with Bypass available | `claude --dangerously-skip-permissions` (guide: `--allow-dangerously-skip-permissions`) |
| Add a project MCP server | `claude mcp add -s project playwright -- npx @playwright/mcp@latest` (run outside Claude, then restart) |
| Undo a declined project MCP prompt | `claude mcp reset-project-choices` |

## Claude Code — slash commands and keys

| Command | Does |
|---|---|
| `/` | List every command (arrow down to browse) |
| `/model` | Pick the model; left/right sets effort (low → medium → high → xhigh → max) |
| `/effort` | Set reasoning effort directly |
| `/context` | Show what fills the context window |
| `/compact` | Summarize the conversation to free context (optional focus instructions) |
| `/clear` | Empty the conversation and start fresh |
| `/usage` | Session cost and plan quota (`/cost`, `/stats` also open it) |
| `/memory` | Edit memory files; turn **auto memory** off |
| `/permissions` | Allow / Ask / Deny / Auto Mode tabs; add rule → choose scope |
| `/mcp` | List MCP servers and their tools |
| `/skills` | List skills and their token cost |
| `/<skill-name>` | Run a skill directly, e.g. `/brand` |
| `/plugin` | Discover / Installed / Marketplaces tabs; install at user or project scope |
| `/reload-plugins` | Reload after installing a plugin |
| `/statusline` | Configure the status line, e.g. "please show a context usage bar with a percentage" |
| `Shift+Tab` | Cycle modes: Auto → Manual → Accept edits → Plan |

## The same commands in other agents (from the course guide)

| What | Claude Code | Codex | Copilot CLI | Cursor CLI | OpenCode | Pi |
|---|---|---|---|---|---|---|
| Model | `/model` | `/model` | `/model` | `/model` | `/models` | `/model` |
| Effort | `/effort` | in `/model` | in `/model` | in `/model` | `/variants` | `/thinking` |
| Usage | `/usage` | `/usage` | `/usage` | `/usage` | `/usage` | `/session` |
| Context | `/context` | `/status` | `/context` | `/context` | sidebar | footer |
| Compact | `/compact` | `/compact` | `/compact` | `/compact` | `/compact` | `/compact` |
| Skills | `/skills` | `/skills` | `/skills` | `/skills` | `/skills` | `/skill:` |
| MCP | `/mcp` | `/mcp` | `/mcp` | `/mcp` | `/mcps` | `/mcp` |
| Plugins | `/plugin` | `/plugins` | `/plugin` | `/plugin` | `/plugins` | `pi install` |

OpenCode: `/connect` picks a model provider.

## Config files

| File | Scope | Holds |
|---|---|---|
| `AGENTS.md` (repo root) | Project | Agent instructions; Claude Code uses `CLAUDE.md` instead if present |
| `CLAUDE.md` containing `@AGENTS.md` | Project | Makes older Claude Code versions read AGENTS.md |
| `.claude/settings.json` | Project (commit) | Permissions, `enabledPlugins` |
| `.claude/settings.local.json` | Local (gitignored) | Your "don't ask again" answers, MCP approvals |
| `.claude/skills/<name>/SKILL.md` | Project | A skill |
| `.mcp.json` | Project | MCP servers |
| `~/.claude/CLAUDE.md`, `~/.claude/settings.json` | User | Personal instructions and settings |
| `~/.claude.json` | Account | Login, trusted folders, personal MCP servers |
| `~/.codex/AGENTS.md` | User (Codex) | Personal instructions |

**Permission rules** (project `settings.json`):
```json
{ "permissions": {
    "allow": ["Bash(npm test)"],
    "ask":   ["Bash(git push *)"],
    "deny":  ["Read(./.env)"] } }
```

**Skill frontmatter:**
```markdown
---
name: brand
description: Accountable's fonts, colors and tone. Use for any UI work.
---
```

**Personal CLAUDE.md rule worth copying:**
```markdown
- Use uv for Python: `uv run` and `uv add`, never `python3` or `pip install`.
```

## Skills and plugins from outside

| Action | Command |
|---|---|
| Install a published skill (any agent, Node 22.20+) | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code` |
| Search skills | `npx skills find` |
| Install a plugin | `/plugin` → Discover → `frontend-design` → Project scope |

## Prompt patterns

**One-shot intent (W1 D1).** The course's prompt, from the resources page:
```text
Build me a simple sales pipeline tracker [like a prototype of salesforce.com] that lets
salespeople look at deals they might close. Build it as an artifact I can open on my phone.
Each deal has a company name, contact, dollar value, and a stage. Show the deals by column,
let me move them between columns, and start with five example deals.
```

**Staged gates (W1 D1).** Send in order, reviewing the output between each. Why each works: [doc_pattern/](../doc_pattern/README.md).
```text
This is my intent:
<intent paragraph>
Do not start development yet. First, please write a detailed spec and get my OK.
```
```text
OK, that's approved. Don't start the build yet. First, please write a detailed plan with success criteria.
```
```text
OK, please start the build.
```

**Prove tool calling is just text (W1 D2).** In any chat LLM:
```text
You have three special abilities called A, B and C. If you want to use one, say "use A".
Now, please use all three abilities.
```

**Move a doc into a skill (W1 D2, course guide):**
```text
Please move docs/BRAND.md into a project skill called brand in .claude/skills/brand/SKILL.md.
Give it a name and a description that says to use it for any UI work, and move all the brand
content into it. Then delete docs/BRAND.md and remove its line from AGENTS.md.
```

**Fill the context to watch `/context` change (W1 D2):**
```text
Please read the entire repo and summarize everything for me. Don't start work.
```

## Git: branch per change, PR to share (W1 D3)

| Action | Command |
|---|---|
| Add your fork as a second remote | `git remote add fork https://github.com/<username>/accountable.git` (after **Fork** on github.com) |
| Start a branch for the change | `git checkout -b mvp` |
| Start from the instructor's Day 2, keeping yours | `git branch my-day2` · `git checkout --no-track -B main origin/week1day2-end` · `git checkout -b mvp` |
| Which branch am I on? | `git branch` (shows `* mvp`) · `git status` |
| Commit a stage deliverable | `git add .` · `git commit -m "<Stage>: <deliverable>"` |
| Check the stage commits | `git log --oneline -7` |
| Merge and tidy up | `git checkout main` · `git merge mvp` · `git branch -d mvp` |
| Catch up to the instructor | `git checkout week1day3-end` |

**Stage commit messages, in order:** `Plan: intent.md agreed` · `Design: spec.md` · `Design: chosen mockup` · `Build: plan.md` · `Build: the MVP` · `Test: check command` · `Deploy: review fixes` · `Maintain: ideas for later`

## Accountable commands (W1 D3)

| Command | Does |
|---|---|
| `npm run dev` | Sets up on first run, starts backend and frontend, prints the address |
| `npm test` (`npm run test`) | Every test layer; fails if any test fails |
| `npm run seed` | Reset to the sample data (asks first; `--yes` skips) |
| `npm run empty` | Delete every record to start with real data (asks first; `--yes` skips) |
| `Ctrl+C` | Stop the app |

## The six-stage prompts (W1 D3)

Why each step works: [Day3_summary.md](Day3_summary.md). How to write each document: [doc_pattern/](../doc_pattern/README.md).

**Plan: interview**
```text
Read docs/intent.md and interview me about anything unclear or missing: scope, users, constraints and what success looks like. Then update intent.md with my answers.
```

**Design: spec**
```text
Read docs/intent.md and write docs/spec.md with the requirements and the design for the MVP. Use the brand skill. List any concerns at the top.
```

**Design: mockups**
```text
Make three different mockups of the MVP's dashboard and pipeline as HTML files in docs/mockups/, following spec.md and the brand skill. Take a screenshot of each with Playwright and save it beside the HTML.
```
Then: "Record my choice and my reasons in docs/spec.md." To combine mockups: "Take the dashboard from mockup 2 and the pipeline from mockup 3, improve the funnel, update spec.md and make another mockup."

**Build: plan**
```text
Read docs/intent.md and docs/spec.md and write docs/plan.md with four sections: Files that change, Order of work, Risks and Proof. Order the work in phases. Proof lists the unit and end-to-end tests. Don't write any code yet.
```

**Build: questions to ask about the plan**
```text
What could this break? Which step is riskiest? What did you decide against?
```
```text
Make a table, spec ID by spec ID, showing which phase delivers each one and which test proves it.
```
```text
Are you satisfied that the packaging structure is well designed and a good foundation for the future? I don't want over-engineered abstractions or helpers, but I do want a sensible foundation for future expansion.
```
```text
I'm not an expert in this area. Justify this choice to me in non-technical terms, with evidence.
```

**Build: the build** (after `/clear`)
```text
Implement docs/plan.md, following its order of work. Write the tests in its Proof section and run them as you go. Leave the commits to me.
```

**Test**
```text
Make sure npm test runs all the unit and end-to-end tests and fails if any fail. Add it to AGENTS.md, run it, fix failures until it passes, and show me the output.
```
```text
Start the app, use Playwright to compare it with the chosen mockup, and fix anything material or unexpected. Show me the screenshots.
```

**Deploy: review** (after `/clear`; repeat until clear)
```text
Review this branch against main with docs/REVIEW.md. Report only, skip style.
```
```text
Record these issues in docs/STATUS.md, then fix them all, including the nits, and test again. Extend the tests to cover these and anything similar in other areas.
```

**Maintain**
```text
Here's what I noticed using the app: [your notes]. Add these to docs/STATUS.md under Ideas for later, one line each.
```

**Share**
```text
Share today's documents in a pull request to community_contributions, following course/for_agents/AGENT_GIT_GUIDE.md.
```

## Mis-heard transcript terms

| Transcript | Likely meaning |
|---|---|
| "cloud agents" | Cloud-hosted coding agents (a Week 2 topic), not "Claude agents". Confirm when covered |
| "a tilde, which is a hyphen that is curly" | `~`, the home folder |
| `/plugins` | `/plugin` in Claude Code; `/plugins` in Codex and OpenCode |
| "Silent Calls section" | The spec's *Calls made where the intent was silent* |
| "Accountable with a CRM" | The `crm/` package inside the backend's `accountable` package |
| "course folder under instructions" | `course/instructions/week1day3.md` in the course repo |
