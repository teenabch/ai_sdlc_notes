# W1 D2 — Coding Agents Crash Course

**Day type:** Practical (yellow day). Three parts: (1) LLMs and agents, (2) the coding-agent landscape and environment setup, (3) configuring a coding agent on the Accountable repo. The instructor uses Claude Code in the VS Code terminal; the course repo has the same steps for other agents ([lecture_code/claude_code.md](lecture_code/claude_code.md) is the Claude Code version).

---

## 1. Key Takeaways

### 1.1 Core Model

1. **A product like ChatGPT is three layers, and most of the magic is above the LLM.** The bottom layer is the **LLM**, which predicts the next token. The middle layer is the **software** that calls it repeatedly (inference: OpenAI API, AWS Bedrock, OpenRouter). The top layer is the **product** (ChatGPT, claude.ai, Claude Code, Cursor). Six tricks turn a next-token predictor into a product: **autoregression** (call it once per token: the inner loop), **chat/instruct** training (with RLHF), **reasoning** (generate thinking tokens first, trained with RLVR), the **illusion of memory** (the LLM is stateless; the whole conversation is resent every call), **context** (extra relevant information in the input; the basis of RAG) and **tools**.

2. **An agent is an LLM with tools in a loop to achieve a goal.** Equivalently: an **LLM in a harness**, where the harness is the software that supplies the tools, runs the loop and holds the goal. Tool calling is mundane: the prompt says "reply with a URL if you want a page", the LLM emits text, and the *software* fetches the page and calls the LLM again. A **coding agent** is an agent whose harness is optimized for writing code. So choosing a coding agent is two choices: the **harness** (Claude Code, Codex, Copilot, Cursor, OpenCode, Pi) and the **model** in it. Two loops run at once: the outer agent loop, and the inner autoregression loop inside every LLM call.

3. **The context window is the budget everything competes for, and progressive disclosure is how you spend it.** ⭐ Every call must fit the system prompt, AGENTS.md/CLAUDE.md, MCP tool definitions, skill frontmatter, the conversation (including every file read) and the output. So you give the agent *pointers*, not contents: AGENTS.md links to `docs/…` files; a skill exposes only its name and description until needed. The agent decides what to read. Compact the conversation before it fills up: a cleaner context is cheaper, faster and often smarter.

4. **Configuration is files at four scopes: managed > local > project > user.** ⭐ For a single setting the higher scope wins; lists (permission rules, instruction files) merge. **Project** scope (`.claude/settings.json`, `.mcp.json`, `.claude/skills/`, plugins in settings.json) is committed and shared with the team. **Local** scope (`.claude/settings.local.json`) is yours for this project and gitignored. **User** scope (`~/.claude/`) is yours across projects. **Managed** is set by IT and overrides everything. The same scope choice comes up for permissions, MCP servers, skills and plugins.

5. **Permissions are a mode plus rules.** Modes (Shift+Tab): Manual, Accept edits, Plan, **Auto** (the default: a separate, cheaper model classifies each action as needing approval or not), and Bypass ("YOLO", only via a launch flag, for containers or VMs). Rules in settings files: **allow**, **ask**, **deny**. Deny wins in every mode. In Auto mode a broad allow rule (`npm run *`) isn't taken on trust. Auto is considered *safer* than Manual because Manual causes decision fatigue: you approve so much that you miss the one that matters.

6. **Extension points go from light to heavy: a pointer in AGENTS.md → a skill → an MCP server → a plugin.** A **skill** is a `SKILL.md` with YAML frontmatter (name, description) in `.claude/skills/<name>/`; it is progressive disclosure with harness conveniences (a free `/name` slash command, on/off switches, scopes), and otherwise the same as an AGENTS.md pointer. **MCP** is a widely adopted standard for plugging *someone else's* tools into any agent (e.g. Microsoft's Playwright server, 25 browser tools). A **plugin** bundles skills, MCP servers, subagents and hooks for one-step install from a marketplace.

### 1.2 Rules & Reflexes

| Rule | Why |
|---|---|
| ⭐ Keep AGENTS.md short and make it an index of pointers to other docs | Pointers cost a few tokens; the agent reads the target only when relevant (progressive disclosure) |
| Use `@path` imports only for what must always be in context (e.g. coding standards) | An import inlines the whole file into every session |
| Phrase instructions as what to do, not what not to do | Agents follow positive directions more reliably |
| Keep personal CLAUDE.md short; remove rules the model no longer needs | Models now do things like root-cause analysis by default; extra rules just add noise |
| Watch for rules that overcorrect | "Avoid purple" meant no purple even when purple was the brand colour |
| Pick the model for the task (intelligence, speed, cost), then test it on *your* task | Benchmarks are blended and can be gamed |
| Stay in Auto mode; use Manual only if you can keep reading every prompt | Decision fatigue turns Manual into rubber-stamping |
| Put secrets in `.env` and add `deny: Read(./.env)` | Deny holds in every mode |
| Add MCP servers, skills and plugins at **project** scope when the team needs them | Project scope is committed; everyone who clones gets the same setup |
| Compact proactively (the instructor does it at ~30% context used) | Less noise in context, faster and cheaper calls; sometimes better answers |
| Turn off auto memory in Claude Code (`/memory`) | Instructor wants full control and no leakage between projects |
| Save the file (the white dot in VS Code) before testing a config change | An unsaved config change doesn't exist on disk, so the agent never sees it |
| When an agent confidently says "got it, this is a known problem", check the evidence first | Agents jump to conclusions from one stale ticket and then rewrite everything |

### 1.3 Worth knowing

- **Pick a model with [artificialanalysis.ai](https://artificialanalysis.ai).** Its key chart plots intelligence (a blended index) against cost on a log scale; the dotted **Pareto front** shows the smartest model at each budget. At recording, Anthropic had long held the top right; Gemini 4 Carbon had just edged past Claude Opus 5.5.
- **Pricing:** quoted per million input tokens and per million output tokens (output usually includes thinking tokens). Cached input tokens are much cheaper, and coding agents gain a lot from prompt caching because they resend large, similar inputs. ~1,000 tokens ≈ 750 English words.
- **Subscriptions are like a gym membership with a quota.** Usage resets periodically (Anthropic: per session window and per week). When quota runs out you wait, or pay API rates.
- **History:** Copilot (2024), Cursor (2024), Claude Code mainstream in early 2025, Codex later in 2025. 2024 was hype over reality (hallucinated APIs, endless apologies). The inflection came around **November 2025** (Claude Opus 4.5): agents now work for hours on large projects. The community is still split.
- **Four surfaces:** desktop app, IDE, web (cloud agent), terminal CLI. Every major agent now offers all four except Pi (CLI only). Claude Code began as a CLI side project by Boris Cherny; its success made every vendor ship a CLI.
- **"Harness" has three meanings:** the agent software itself; that software plus the chosen model; or, in *harness engineering* (W1 D4), the software plus how you configure it (permissions, sandboxes, tools).
- **Code Mode:** instead of calling a tool directly and getting the full result back, the LLM writes a script that calls the tool and post-processes the output in a sandbox, returning only what it needs. It's on by default for MCP in Pi and OpenCode, and Codex is working on it. Claude Code doesn't use it; per the course guide it saves context with **MCP tool search** (only tool names load up front).
- **Four ways to follow the course:** Claude Code at $20/month (recommended); your own paid agent; OpenCode or Pi with free or cheap models (rate limits, patience); or check out the instructor's branch at each step and read the code.
- **Where skills get used most:** for proprietary abilities in your own repo (e.g. a brand skill), more than marketplace skills. Vercel runs a public skills marketplace at skills.sh.

---

## 2. Terminology

| Term | Meaning |
|---|---|
| **LLM** | A deep neural network (usually a transformer) trained to predict the next token; "really good predictive text" |
| **Generalizing** | Giving good predictions on inputs never seen in training: the goal of data science |
| **Token** | A text fragment (a few characters to a word or two). ~1,000 tokens ≈ 750 words |
| **Autoregression** | Calling the LLM once per output token, appending each token to the input. The *inner loop* |
| **Chat / Instruct** | Further training on user/assistant turns so the model answers rather than continues. Paired with **RLHF** (reinforcement learning from human feedback) |
| **Reasoning / thinking** | Training the model to generate its approach before the answer; improves results. Paired with **RLVR** (reinforcement learning with verifiable rewards), a key reason coding agents got strong |
| **Illusion of memory** | The LLM is stateless; the harness resends the whole conversation every call |
| **Input context** | Everything sent: system prompt (instructions, tool definitions, output schemas), conversation history, user prompt, relevant context |
| **Output / reasoning tokens** | What the model generates; thinking tokens are sometimes priced separately, usually as output |
| **Context window** | Maximum input + output size for one call (Claude Opus 5.5: 1M tokens) |
| **Prompt caching** | The provider reuses computation for a repeated input prefix and charges less for cached input tokens |
| **Agent** | An LLM with tools in a loop to achieve a goal (Hugging Face/Anthropic early 2025: "an LLM controls the workflow") |
| **Harness** | The software around the LLM: tools, loop, goal. Agent = LLM + harness |
| **Coding agent** | An agent whose harness is optimized for writing software |
| **AGENTS.md** | Instruction file the agent loads at every start and after every compaction. The cross-agent standard; Claude Code uses CLAUDE.md instead if one exists |
| **Progressive disclosure** | Give the agent pointers and let it decide what to read, instead of loading everything |
| **Import (`@path`)** | Inlines a file into AGENTS.md/CLAUDE.md; always loaded |
| **Scope** | Where a setting lives and who it affects: managed, local, project, user |
| **Permission mode** | Manual, Accept edits, Plan, Auto, Bypass (YOLO) |
| **MCP** | Model Context Protocol: a standard way to connect other people's tools to any agent |
| **Code Mode** | The LLM writes code that calls tools and filters results, instead of calling tools directly |
| **Skill** | A `SKILL.md` with name/description frontmatter (always loaded) and a body (loaded on demand) |
| **YAML frontmatter** | The block between `---` lines at the top of a markdown file |
| **Plugin** | A bundle of skills, MCP servers, subagents and hooks installed from a marketplace |
| **Compacting** | The agent rewrites the conversation history as a summary to free context |
| **Context rot** | Quality falls as context fills with noise, or details are lost in a bad compaction |
| **Decision fatigue** | Approving so many prompts that you stop reading them |

---

## 3. Frameworks & Services

**Coding agents (harness × model):**

| Harness | Designed for | Surfaces |
|---|---|---|
| **Claude Code** | Anthropic Claude models | CLI (original), IDE, desktop, web |
| **Codex** | OpenAI models | All four |
| **GitHub Copilot** | Many models | All four (some enterprises disable the CLI) |
| **Cursor** | Its own models (Grok, now that SpaceX owns Cursor), plus others | All four |
| **OpenCode** | Almost any model; OpenCode Zen (free/cheap), OpenCode Go (subscription) | Most |
| **Pi** | Almost any model; light and unopinionated; a fan favourite | CLI only |

**Models named at recording:** Claude Opus 5.5 (and Fable 5.1), GPT-6.1 / GPT-6 Astra, Gemini 4 Argon (Gemini 4 Carbon just announced, not yet on API), Grok 4.7, Kimi K3.1, Qwen3.8-Max.

**Other services:** OpenAI API, AWS Bedrock (inference), OpenRouter (routes to inference providers behind one API), Artificial Analysis (model comparison), Playwright MCP (Microsoft; browser automation tools for agents; needs Chrome), skills.sh (Vercel's skills marketplace), Anthropic's official plugin marketplace (built into Claude Code). Products built on LLMs: Atlassian Rovo, Duolingo Premium.

See [framework.md](../framework.md).

---

## 4. Commands & Code

All commands are in [tools_and_commands.md](tools_and_commands.md). The pieces you write by hand:

**Project permissions** (`.claude/settings.json`, written by `/permissions` at project scope):
```json
{
  "permissions": {
    "allow": ["Bash(npm test)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)"]
  }
}
```

**A skill** (`.claude/skills/brand/SKILL.md`, the old `docs/BRAND.md` content below the frontmatter):
```markdown
---
name: brand
description: Accountable's fonts, colors and tone. Use for any UI work.
---
<brand guidelines>
```

**Instructor's personal `~/.claude/CLAUDE.md`** (paraphrased): keep communication down to earth; avoid "it's not X, it's Y"; in UI avoid overused gradients and thin one-edge borders; identify root cause before fixing, prove with evidence; use uv (`uv run`, never `python3`; `uv add`, never `pip install`); no emojis in code, print statements or logs; keep README.md concise.

---

## 5. Workflows

### 5.1 Environment setup (once)
1. Install **VS Code**. Open a terminal: View → Terminal, or Ctrl+backtick.
2. `git --version` (Mac auto-installs; PC: `winget install` from the setup instructions).
3. `node --version` (instructor: v26; PC `winget`, Mac via nodejs.org + nvm).
4. `uv --version` (one-line installer from the setup instructions).
5. If a command isn't found after installing: open a new terminal, restart VS Code, or reboot.
6. Install a coding agent from the repo's `coding_agents/` guides. Claude Code: Pro plan or higher, install, `claude`, `/login`.
7. `cd ~` → `cd projects` (or `mkdir projects` first) → `git clone https://github.com/ed-donner/accountable` → open the `accountable` folder in VS Code (the file tree header must say *Accountable*).
8. Run `claude` in the VS Code terminal, trust the folder, then `/memory` → turn off auto memory.

### 5.2 Day 2 configuration of Accountable
1. Read `AGENTS.md` and `docs/intent.md` (right-click → Open Preview).
2. Create or edit `~/.claude/CLAUDE.md` with your personal preferences. Save.
3. Explore the project `.claude/` and home `~/.claude/` folders (show hidden files: Cmd+Shift+. on Mac; View → Show → Hidden items on Windows).
4. `/permissions` → add allow `Bash(npm test)`, ask `Bash(git push *)`, deny `Read(./.env)`, each at **Project settings**.
5. Outside Claude: `claude mcp add -s project playwright -- npx @playwright/mcp@latest` → restart `claude` → choose "Use this MCP server" → `/mcp` shows playwright with 25 tools.
6. Create `.claude/skills/brand/SKILL.md` with frontmatter, paste in `docs/BRAND.md`, delete `docs/BRAND.md` and its line in AGENTS.md → restart → `/skills` shows `brand` (~20 tokens) → `/brand` exists → ask "what fonts will you use?" to see the skill load.
7. `/plugin` → Discover → `frontend-design` → Project scope → appears in `settings.json` under `enabledPlugins`.
8. `/context` → read the repo → `/context` again → `/compact` → `/context` → `/clear`.
9. Optional: `/statusline` → "please show a context usage bar with a percentage".
10. `git add .` → `git commit -m "Day 2 setup"`. Or skip it all: `git checkout week1day2-end`.

### 5.3 Context hygiene loop
Watch the context bar → around a third to a half full, run `/compact` (keeps a summary, rereads AGENTS.md and skill frontmatter) → or `/clear` to start fresh → or Ctrl+C twice and restart.

---

## 6. Architecture Notes

**How tool calling actually works:**
```
User → Software (harness) → LLM: "…if you want a web page, reply with its URL"
                          ← LLM: "https://…"          (just tokens)
       Software fetches the page itself
       Software → LLM: conversation + page contents   (repeat until the goal is met)
```

**Where config lives (Claude Code):**

| Location | File | Scope |
|---|---|---|
| Repo root | `AGENTS.md` / `CLAUDE.md` | Project (CLAUDE.md overrides AGENTS.md) |
| Repo root | `.mcp.json` | Project MCP servers |
| Repo `.claude/` | `settings.json` | Project: permissions, enabled plugins |
| Repo `.claude/` | `settings.local.json` | Local: gitignored; your "don't ask again" answers, MCP approvals |
| Repo `.claude/` | `skills/`, `agents/`, `rules/`, `commands/` | Project |
| `~/.claude/` | `CLAUDE.md`, `settings.json`, personal skills, plugins | User |
| `~` | `.claude.json` | Account login, trusted folders, personal MCP servers |
| Codex | `~/.codex/AGENTS.md` | User (other agents: see the repo's `coding_agents/`) |

**What fills the context window (`/context`):** system prompt · MCP tools · memory files (AGENTS.md/CLAUDE.md, project and user) · skills frontmatter · messages (conversation, including files read) · free space.

**Accountable repo after Day 2:**
```
accountable/
├── .claude/
│   ├── skills/brand/SKILL.md
│   ├── settings.json          permissions + enabledPlugins
│   └── settings.local.json    gitignored
├── assets/  community_contributions/  course/
├── docs/   intent.md  STATUS.md  TECH_STACK.md   (BRAND.md removed)
├── .mcp.json                  playwright
├── AGENTS.md                  no longer points to BRAND.md
└── README.md
```

---

## 7. The 18 Frustrations

The instructor's list of coding-agent downsides. The first ten have all improved over the past year; the last eight are newer. **Mitigation starts with awareness**; the rest of the course is about mitigating them.

| # | Frustration | What it looks like |
|---|---|---|
| 1 | Confidently wrong | Hard to argue with; worse outside Python/TypeScript (e.g. Verilog); worst when someone forwards it to you in bold |
| 2 | Over-engineering | Helper classes, abstractions, defensive code |
| 3 | Obviously LLM-generated | Purple hues, side-lines, "it's not X, it's Y" |
| 4 | Jumping to conclusions | "Got it, this is a known problem" from one stale ticket, then an hour of rewrites |
| 5 | Verbose | Hundred-line READMEs, emojis, exception handlers everywhere; PRs of 10,000+ lines and 20+ files |
| 6 | Out-of-date knowledge | Swaps a newer model name or API for an older one it knows |
| 7 | Context rot | Quality drops as context fills; amnesia after a bad compaction |
| 8 | Prompt injection | Instructions hidden in an MCP result or web page, e.g. leak credentials |
| 9 | Sycophancy | "You're absolutely right", even when you're wrong |
| 10 | Destructive actions | Irreversible operations |
| 11 | Skills atrophy | Humans know the details less and less |
| 12 | Complacency | A few successes, then you stop checking |
| 13 | Slopification | Repos gradually fill with impenetrable classes and READMEs |
| 14 | Over-tenacity | Editing tests or hard-coding results to make them pass |
| 15 | Review asymmetry | More good work arrives than you can review; security teams flooded with reports |
| 16 | Bad actors | Attackers have the same tools |
| 17 | Productivity tax | Your 10× gain imposes, say, a 10% reading tax on 100 colleagues; worse for generated reports and emails |
| 18 | Lost joy of the craft | Some joy lost, some gained (e.g. building frontends); the instructor calls it net positive |

**Example of #4 (instructor, same day):** a student hit a `NameError` from running notebook cells out of order. Their agent decided packages were missing, reinstalled the environment globally and rewrote the notebook. The student then believed the agent over the instructor.

---

## 8. Gotchas

| | Gotcha | Why it matters |
|---|---|---|
| ⚠️ | A `CLAUDE.md` in the repo means Claude Code ignores `AGENTS.md` | Your cross-agent instructions silently stop applying |
| ⚠️ | At the "new MCP server found" prompt, pressing Enter picks *Continue without* | The server isn't enabled; fix with `claude mcp reset-project-choices` |
| | `claude mcp add` without `-s project` stores the server in `~/.claude.json` | Nothing is committed; teammates don't get it |
| | Restart Claude Code after adding an MCP server or skill | It isn't picked up mid-session |
| | Unsaved file (white dot) in VS Code | The change isn't on disk |
| | Hidden folders (`.claude`) don't show by default | Mac: Cmd+Shift+.; Windows Explorer: View → Show → Hidden items |
| | `/plugins` (lecture) vs `/plugin` (course guide) | Both used on screen; `/plugin` is the documented command |
| | Bypass mode needs a launch flag | Lecture: `--dangerously-skip-permissions`; guide: `--allow-dangerously-skip-permissions` adds it to the Shift+Tab cycle |
| | Thinking tokens are often billed as output tokens | Reasoning-heavy runs cost more than the visible answer suggests |
| | Quit Claude Code with Ctrl+C twice | Not obvious the first time |

---

## 9. Resources

- Course repo: `github.com/ed-donner/accountable` (setup instructions; `course/coding_agents/` has one guide per agent, with each agent's features and differences from Claude Code)
- Branch to catch up: `week1day2-end`
- [artificialanalysis.ai](https://artificialanalysis.ai): find the intelligence vs cost chart and check who holds the Pareto front today
- Claude Code install: claude.com/claude-code · plans at claude.com/pricing
- skills.sh (Vercel skills marketplace) · `npx skills add …`
- Homework (still due before W1 D3): skim Anthropic's AI-Native SDLC playbook
- Assignments: scroll through every `/` command in your agent; write your own personal CLAUDE.md; set the three permissions; install a plugin

---

## 10. Course vs current facts

Recorded as the course states them. Check before relying on them:

| Course says | Note |
|---|---|
| Latest Anthropic models: Opus 5.5 and Fable 5.1 | Fable 5.2 is now out |
| Gemini 4 Carbon just released, tops the leaderboard, not yet on API | Leaderboards move weekly; check artificialanalysis.ai |
| Cursor is owned by SpaceX and leads with Grok models | Course claim at recording |
| Claude Code doesn't use Code Mode | Course guide: uses MCP tool search instead |
| Claude Code reads AGENTS.md when no CLAUDE.md exists | Course guide: from v2.1.277; older pinned versions need a `CLAUDE.md` containing `@AGENTS.md` |

---

## 11. Next

**W1 D3:** Anthropic's AI-Native SDLC in full. Harness engineering is W1 D4; subagents, hooks and security come later.
