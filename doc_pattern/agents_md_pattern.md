# AGENTS.md / CLAUDE.md Pattern

Standing instructions the agent loads at the start of every session and after every compaction. Not a gate in the intent → spec → plan chain; it is the context every step of the chain runs in.

## Purpose

Answers: **what does the agent always need to know about this repo, and where does it find the rest?**

Two kinds (W1 D2):

| Kind | Location | Shared? |
|---|---|---|
| Project | `AGENTS.md` at the repo root (cross-agent standard). Claude Code uses `CLAUDE.md` instead if one exists | Committed; whole team |
| Personal | `~/.claude/CLAUDE.md` (Claude Code), `~/.codex/AGENTS.md` (Codex); others in the course's `coding_agents/` guides | You, across all projects |

Both are loaded together and merged.

SDLC stage: not tied to one stage; the Anthropic SDLC treatment comes in W1 D3.

## Must contain

**Project file**
- One line on what the repo is.
- A **"where to find things"** section: one pointer per doc (`docs/intent.md`, `docs/TECH_STACK.md`, `docs/STATUS.md`), so the agent reads each only when needed.
- Standing instructions written as things to do (e.g. "update STATUS when you finish a piece of work").
- `@path` imports only for content that must always be in context, such as coding standards.

**Personal file**
- A few short preferences that apply to every project: tooling (`uv run` / `uv add`, never `pip install`), tone, output style (concise READMEs, no emojis in code or logs).

## Good example

Accountable's `AGENTS.md` (W1 D2): says the repo is part of a course and points to `course/for_agents` for student help, then lists what's being built, the tech stack, the look, and status, each as a path to a doc.

Instructor's personal CLAUDE.md, paraphrased: down-to-earth communication; no "it's not X, it's Y"; avoid overused gradients and one-edge borders in UI; root cause before fixing, with evidence; uv for Python; no emojis in code, prints or logs; concise README.md.

## Review checklist

- [ ] Is it short and crisp? Could any section be a pointer instead of content?
- [ ] Is each instruction phrased as what to do rather than what not to do?
- [ ] Are `@` imports limited to what truly must be in every session?
- [ ] Does any rule overcorrect (would it block a legitimate case, like a brand colour)?
- [ ] Is any rule now redundant because the model does it anyway?
- [ ] Project file: does it hold only what the whole team should share?
- [ ] Is there both a `CLAUDE.md` and an `AGENTS.md` in the repo? Claude Code will ignore the AGENTS.md.

## Anti-patterns

| Anti-pattern | Cost |
|---|---|
| Piling everything into AGENTS.md | Fills the context window every session; more noise, less signal |
| Importing every doc with `@` | Same as above, while looking well organised |
| Mostly "don't…" rules | Agents follow positive instructions more reliably |
| Over-broad style bans ("avoid purple") | The agent applies them even where they're wrong |
| Stale rules from older models ("always find the root cause") | Noise; models now do this by default |
| Personal preferences in the project file | Imposes them on the team |

## Prompt to generate it

Not yet covered. The course writes these by hand.

## Source

W1 D2 — part 3, AGENTS.md, personal CLAUDE.md and progressive disclosure.

## From my own use

*Nothing yet.*
