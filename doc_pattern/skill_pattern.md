# Skill (SKILL.md) Pattern

A markdown file that gives the agent one ability, loaded only when needed. Standing context, like AGENTS.md, rather than a gate in the chain.

## Purpose

Answers: **when should the agent pull in this know-how, and what is it?**

Location: `.claude/skills/<name>/SKILL.md` (project scope) or the user-level skills folder. Other agents use similar layouts; see the course's `coding_agents/` guides.

## Must contain

- **YAML frontmatter** between `---` lines, always in context:
  - `name`: the skill's name; also becomes the `/name` command.
  - `description`: what it covers **and when to use it**. This is the trigger the agent reads to decide whether to load the rest.
- **Body:** the markdown the agent needs to do the job, read only when the skill is loaded.
- Optional: references to other files or a `scripts/` subfolder in the same directory, which the agent reads or runs only if needed.

## Good example

Accountable's brand skill (W1 D2):
```markdown
---
name: brand
description: Accountable's fonts, colors and tone. Use for any UI work.
---
<the full content of the old docs/BRAND.md>
```
Costs ~20 tokens until UI work comes up. Asking "what fonts will you use when creating UIs for this project?" loads it.

## Review checklist

- [ ] Does the description say *when* to use it, in words that match how the task will be phrased?
- [ ] Is the description short? It's paid for in every session.
- [ ] Is the body self-contained, or does it point to files in the skill's own folder?
- [ ] Was the old doc, and its AGENTS.md pointer, removed so there's one source?
- [ ] Is it at the right scope (project for team know-how, user for personal)?
- [ ] Does `/skills` list it after a restart?

## Anti-patterns

| Anti-pattern | Cost |
|---|---|
| Description says what, not when | The agent never decides to load it |
| Keeping the old doc alongside the skill | Two sources drift apart |
| Making a skill when an AGENTS.md pointer would do | Not harmful, but it adds nothing beyond `/command` and scoping |

## Prompt to generate it

From the course guide (W1 D2):
```text
Please move docs/BRAND.md into a project skill called brand in .claude/skills/brand/SKILL.md.
Give it a name and a description that says to use it for any UI work, and move all the brand
content into it. Then delete docs/BRAND.md and remove its line from AGENTS.md.
```

## Source

W1 D2 — part 3, skills.

## From my own use

*Nothing yet.*
