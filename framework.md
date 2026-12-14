# Frameworks, Tools & Services

## At a glance

| Tool | What it is | Used for in the course | First seen |
|---|---|---|---|
| **claude.ai** | Anthropic's chat app (free and paid plans) | Fast prototypes from a one-paragraph intent; an ad hoc intent → spec → plan → build | W1 D1 |
| **Claude artifacts** | Runnable apps or pages that claude.ai builds and hosts | Viewing the prototype on desktop and phone | W1 D1 |
| **Claude Code** | Anthropic's coding agent | Main coding agent; named on Day 1 | W1 D1 (named) |
| **Cursor** | AI code editor with an agent | Named on Day 1 | W1 D1 (named) |
| **GitHub Copilot** | GitHub's coding assistant and agent | Most-requested in job postings | W1 D1 (named) |
| **Codex** | OpenAI's coding agent | Named on Day 1 | W1 D1 (named) |
| **Jira** | Atlassian work tracker | Level-4 example: a ticket assigned to an agent, which raises a PR | W1 D1 (named) |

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

## Coding agents: Claude Code, Cursor, GitHub Copilot, Codex

**What they are:** Tools that read and write code in your repo autonomously.

**Job-market signal (W1 D1, instructor's analysis):** Of postings that name a tool, the most requested are Copilot, Claude Code and Cursor, then Codex.

*Commands, config and extension points (MCP, skills, subagents, hooks) start in W1 D2.*
