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

## Mis-heard transcript terms

| Transcript | Likely meaning |
|---|---|
| "cloud agents" | Cloud-hosted coding agents (a Week 2 topic), not "Claude agents". Confirm when covered |
| "a tilde, which is a hyphen that is curly" | `~`, the home folder |
| `/plugins` | `/plugin` in Claude Code; `/plugins` in Codex and OpenCode |
