# AI SDLC — Learning Repository

## Project Overview
Study notes for a 2-week course: lecture transcripts, organized summaries, cheat sheets and cumulative references, built up day by day.

This repo is for **learning**. Files hold what the course teaches, in its current best form. They are **not a log**:
- No changelogs, progress trackers, "files updated" lists, session notes or dated history, in any file.
- When understanding changes, rewrite the content in place. Cross-day links such as "W2 D3 refines this" are knowledge, so they stay.
- Don't record in this file which days are done or how a rule came about. State the rule only.

## Course Details
- **Course**: AI SDLC: The AI-Native Software Engineer (part of the instructor's "AI-Native" program)
- **Platform**: Udemy
- **Instructor**: Ed Donner. Questions go to the Udemy Q&A.
- **Length**: 2 weeks, 5 days each. Days are colour-coded **theory**, **practical** or **project**.
- **Audience**: Experienced engineers new to coding agents, and individual coding-agent users who haven't worked at team scale. Newcomers can follow, but W1 D2 is an intense crash course; the instructor's *AI Coder* course is the stepping stone.
- **Goal**: Work as an AI-native software engineer: deliver code at coding-agent speed while staying accountable for quality through intent, judgment and taste, as an individual and across a team.
- **Main reference framework**: Anthropic's AI-Native SDLC, compared against AWS, Atlassian, Google and OpenAI (see `sdlc.md`).

## Curriculum

The course frames coding-agent adoption as five levels: (1) AI autocomplete or chat, (2) an individual using a coding agent, (3) a team using coding agents with shared practices and an SDLC, (4) agents as independent team members, (5) autonomous agent teams. A higher level is not automatically better. Refine this table from what each week actually covers.

| Week | Theme | Levels | Key Topics |
|---|---|---|---|
| **Week 1** | Ready for industry today | 2–3 | AI SDLC intro, coding-agent crash course, Anthropic's AI-Native SDLC, harness engineering, subagents and agent teams |
| **Week 2** | Ready for the industry of the future | 3–4 | Industry AI SDLC practice (AWS, Atlassian and others), team delivery at coding-agent speed, large codebases, enterprise security and testing, cloud agents, software factories, capstone |

Topics the course promises, by area:

| Area | Topics |
|---|---|
| **Human role** | Intent, judgment, taste, accountability; avoiding becoming a full-time code reviewer |
| **Coding agents** | Claude Code, Cursor, GitHub Copilot, Codex; MCP, skills, subagents, hooks |
| **AI SDLC** | Anthropic AI-Native SDLC (Plan, Design, Build, Test, Deploy, Maintain); AWS AI-DLC v2; Atlassian AI SDLC playbook; spec-driven development |
| **Harness engineering** | The scaffolding around a coding agent that makes its results reliable |
| **Team scale** | Shared rules and standards, common process, governance across teams |
| **Enterprise** | Large codebases, security, testing, evals |
| **Frontier** | Agents as team members, cloud agents, software factories |

## The Project
The course builds one product across both weeks, ending in a capstone. It's called **Accountable**. It starts as a CRM, much like the Day 1 sales pipeline prototype, and grows into a complete **business operating system**. Each student builds their own version for a business area of their choice. The name has two meanings: it's an account-management business OS, and a human stays accountable for the product.

- **The user's domain:** undecided.
- **Repo:** a clone of `github.com/ed-donner/accountable`; instructor checkpoints are branches such as `week1day2-end`.

Day-level material stays in the week folders. **`project.md`** holds the view across weeks: the current architecture, key decisions and open gaps. Keep it describing the current state, not a timeline.

## Key Technologies
Refine this table as the course introduces tools.

| Layer | Technology |
|---|---|
| **Coding agents** | Claude Code, Cursor, GitHub Copilot, Codex, OpenCode, Pi |
| **Agent extensions** | MCP (Playwright), skills, plugins, subagents, hooks |
| **Dev environment** | VS Code, git (branch per change, fork + PR), Node, uv |
| **Accountable stack** | React + Vite + TypeScript, FastAPI (Python 3.12), SQLite via SQLAlchemy Core; later Supabase, Render |
| **Testing** | Vitest, pytest, Playwright Test, behind one `npm test` |
| **Quality gates** | Prettier, ESLint, Ruff, tsc, ty, gitleaks, coverage floor, behind one `npm run check` |
| **Hooks & CI** | Claude Code hooks (`Stop`, `PreToolUse`), lefthook (git pre-commit), GitHub Actions |
| **Model choice** | artificialanalysis.ai |
| **Prototyping** | claude.ai artifacts |
| **Work tracking** | Jira / Atlassian |
| **SDLC frameworks** | Anthropic AI-Native SDLC, AWS AI-DLC v2, Atlassian AI SDLC playbook |

## Folder & File Structure

```
ai_sdlc/
├── CLAUDE.md                # This file
├── sdlc.md                  # How each vendor frames the AI SDLC, compared
├── framework.md             # Every tool and service the course covers
├── design_pattern.md        # Workflow and team patterns for coding agents
├── doc_pattern/             # How to write each document that steers an agent
│   ├── README.md            # The chain, cross-chain rules, index, card format
│   ├── intent_pattern.md
│   ├── spec_pattern.md
│   └── plan_pattern.md      # More files as the course adds document types
├── metrics.md               # Every metric used to judge coding agents, the SDLC and its output
├── project.md               # Accountable: current architecture, decisions, gaps
├── business_solution.md     # The domain's business needs → the implementation that meets each
├── engineering_decision.md  # Instructor's engineering judgment — GATED, rule 12
├── business_decision.md     # Instructor's commercial and career judgment — GATED, rule 12
├── lessons.md               # One-page summary of the two judgment files, by theme
├── Week1/
│   ├── Day1_raw.md          # Lecture transcript or raw notes
│   ├── Day1_summary.md      # Organized summary
│   ├── lecture_code/        # Course-provided labs, coursework and specs
│   │   └── plan_X/          # The user's own project documents from Day X
│   ├── code_example/
│   │   ├── DayX.md          # Created ONLY on request
│   │   └── agentic_coding_X.md  # Ask first when lecture_code/plan_X/ exists
│   ├── week_summary.md      # Recall layer for the week
│   └── tools_and_commands.md # Cheat sheet for the week
├── Week2/                   # Same structure
└── graphify-out/            # Knowledge graph output — don't edit by hand
```

Cite days as `W2 D3`.

### Where new material goes
Each subject has one home. Other files link to it rather than repeating it.

| When the course teaches… | Home | Example |
|---|---|---|
| A way to write or review an intent, spec, plan or other steering document | `doc_pattern/<type>_pattern.md` | A spec template, a plan review checklist |
| A rule that spans the document chain | `doc_pattern/README.md` | "The agent stops at every gate for human approval" |
| A vendor's AI SDLC | `sdlc.md` | Anthropic AI-Native SDLC, AWS AI-DLC v2 |
| A tool or service | `framework.md` | Claude Code, hooks, MCP |
| A workflow or team way of working | `design_pattern.md` | Staged gating, subagents, shared team rules |
| A copy-paste command or prompt | `WeekX/tools_and_commands.md` | Gate prompts, CLI commands |
| Something applied to the user's product | `project.md` / `business_solution.md` | The Accountable intent and specs |

A topic that spans several homes is split between them. For example, spec-driven development: the method goes in `design_pattern.md`, how to write its specs goes in `spec_pattern.md`, and a vendor's version goes in `sdlc.md`.

### File Purposes
- **DayX_raw.md** — Pasted by the user and left as-is. **Never edit.**
- **DayX_summary.md** — The full detail for a day. Format in rule 2.
- **week_summary.md** — A scannable recall layer, not a second copy of the day summaries. Format in rule 6.
- **tools_and_commands.md** — Scannable cheat sheet of every CLI command, config, prompt pattern, slash command and shortcut from the week. Essentials only. No gotchas, except a short block for mis-heard transcript terms.
- **lecture_code/** — Labs, coursework and specs taken from the course materials. Treat as source material: see rule 9.
- **lecture_code/plan_X/** — The documents the user produced on their own Accountable build on Day X (e.g. `intent.md`, `spec.md`, `plan.md`, `REVIEW.md`, `STATUS.md`, `TECH_STACK.md`). These are the user's work, not course material: compare them with the instructor's version, and feed them into the "From my own use" sections of `doc_pattern/`, into `project.md` and into the day summary's "Your build" section. Never edit them.
- **sdlc.md** — Every published AI SDLC framework the course covers. It opens with an at-a-glance table (`| Publisher | Name | Stages | Artifact per stage | Vendor tilt | First seen |`). Each framework gets the same card: **Stages**, **Documents and gates**, **Human role**, **Tooling it assumes**, **Vendor pitch to discount**, **Source**. It ends with **Where they agree**, **Where they differ**, and a mapping to the five adoption levels. Record each framework as its publisher presents it, and keep the instructor's critique separate.
- **framework.md** — For each tool or service: what it is, what it's for, key commands and config, gotchas. Keep an at-a-glance table at the top.
- **design_pattern.md** — Two parts. **Workflow patterns**: intent → spec → plan → build, spec-driven development, harness design, context and rules files, subagents, agent teams, hooks as guardrails, test-first with agents. **Team patterns**: shared standards, review strategy, governance across teams, agents as teammates, human approval gates. For each: its shape, when to use it, a course example, trade-offs. Include a "Choosing a Pattern" guide.
- **doc_pattern/** — How to write and review each document in the chain (intent, spec, plan, and any document type the course adds later). One file per document, `<type>_pattern.md`, each using the card in `doc_pattern/README.md`: **Purpose**, **Must contain**, **Good example**, **Review checklist**, **Anti-patterns**, **Prompt to generate it**, **Source**, **From my own use**. Rules that span the chain go in the README. Record only what the course teaches, cited by day. Write "Not yet covered" rather than filling gaps from general knowledge. The **From my own use** sections are the user's and stay separate from course content. When the course adds a document type, create its file and add a row to the README index.
- **metrics.md** — Every metric the course uses to judge coding agents, the SDLC or the software they produce, grouped by family: delivery flow (PR volume, review time), quality (defects, AI slop, test and eval results), cost and usage (tokens, spend caps), market signals. Opens with an at-a-glance table (`| Metric | Answers | Blind spot | First seen |`) and the ground rules that apply to all metrics. Each metric gets the same card: **Measures**, **Formula**, **Worked example** (one small example with course numbers), **Blind spot**, **Code or source**. Ends with a "Choosing a Metric" guide. Merge new content into the existing card for that metric rather than adding a per-day section.
- **project.md** — See *The Project*.
- **business_solution.md** — Each business need of the user's Accountable domain: why the business cares, the implementation that meets it, the evidence so far and its status. Ends with a reverse index from implementation to needs. Not gated; it records needs and course implementations, not the instructor's judgment.
- **code_example/agentic_coding_X.md** — A reusable guide built from `lecture_code/plan_X/`, for driving a coding agent on *any* project, not only Accountable. It explains why each document exists and how it's structured. Format:
  - It opens with a source line and an **Overview** table (`| Sections | Lab part | What it builds |`).
  - It holds the file set (a table of each file, the question it answers, who writes it, who approves it, its stage and its commit) and why the work is split this way.
  - One section per document: why it exists, a fill-in skeleton, what made the user's version work, the prompt, and what to check before committing.
  - How the files link (traceability).
  - A session-flow table, and a table for scaling the set up or down to other kinds of project.

  Quote the user's documents as examples, but keep the guide project-agnostic.
- **code_example/DayX.md** — The day's reusable snippets, prompts and config in lab order, each with a one-line what/why. No theory. Opens with an **Overview** table under the source line: `| Sections | Lab part | What it builds |`, one row per group of numbered sections, covering every section.
- **engineering_decision.md** — How the instructor decides on workflow, harness design, tooling, architecture, code practice, review and failure modes. Not what tools do.
- **business_decision.md** — How the instructor reasons about team adoption, cost of agents, vendor claims, careers and the job market, and ROI.
- **lessons.md** — The course's lessons on one page: a theme table, then per theme 2–3 sentences, a "Seen in" line and a "Details" line naming the judgment entries. It summarizes approved entries only and has no content of its own. **Keep it small:** at most ~30 themes, each no more than 4 lines. Fold a new entry into an existing theme where it fits; add a theme only when none does; merge themes before exceeding the cap. Update it whenever judgment entries are approved.

## What to Track

| Category | What belongs here |
|---|---|
| **AI SDLC frameworks** | Stages, documents, gates and human roles in each vendor's lifecycle |
| **Coding agents & tools** | Claude Code, Cursor, Copilot, Codex, MCP, skills, subagents, hooks |
| **Commands & Config** | CLI commands, slash commands, rules and context files, prompt patterns |
| **Workflow** | Intent, spec, plan, build, test, review; where the human gates sit |
| **Harness engineering** | Rules, context, hooks and checks that make agent output reliable |
| **Team practice** | Shared standards, review load, governance, adoption levels |
| **Quality & testing** | Tests, evals, code review, security at enterprise scale |
| **Key Concepts & Vocabulary** | Definitions and mental models; note terms that mean two things (e.g. ADLC) |
| **Gotchas & Pitfalls** | Output that looks right but isn't, silent failures, anti-patterns |
| **Industry & Careers** | Job-market data, role expectations by seniority, adoption trends |
| **Engineering / Business Judgment** | The instructor's thinking habits — proposals only, rule 12 |
| **Resources & Links** | URLs, docs, playbooks, repos from lectures |

## Learning Principles
- **Learn by doing** — the labs and the project are where the learning happens.
- **Intent first** — state clearly what you want before an agent builds anything.
- **Stay accountable** — AI-generated code is still your code. Understand it before you accept it.
- **Gate the work** — spec and plan get human review before the build; a demo isn't proof.
- **Root-cause debugging** — find the underlying fault, and give an agent full context, not just the error line.
- **Production-grade, not demo-grade** — tests, security, review and maintainability are part of the job.
- **Transferable skills** — favor practices that work across coding agents, and note what is vendor-specific.

## Guidelines for Claude

1. When the user provides lecture notes, save them as `DayX_raw.md` (unless already there), then create `DayX_summary.md`.

2. **Summary format.** Include what's relevant: Key Takeaways, Terminology, Frameworks & Services, Commands & Code, Workflows, Architecture Notes, Gotchas, Resources. §1 Key Takeaways must be **tiered, never a flat list**, because a flat list loses the ranking.

   | Tier | Question | Form |
   |---|---|---|
   | **§1.1 Core Model** | What is this thing? | 3–6 numbered prose paragraphs: the ideas everything else follows from |
   | **§1.2 Rules & Reflexes** | What will bite me? | Table of ~8–13 rows with a `why` column |
   | **§1.3 Worth knowing** | What else came up? | Bullets. Optional; omit rather than pad |

   Rename the tiers when the day has a different shape, and add a one-line note saying why:

   | Day type | §1.1 | §1.2 |
   |---|---|---|
   | Setup / provisioning | **The Chain** — steps done once | **Traps**, with a "cost of missing it" column |
   | Pure theory or market overview | **Core Model** | **Claims to hold at arm's length** — vendor framing, unquantified assertions |
   | Orientation / logistics | **The shape of the course** | **Decisions to make before you start** |

   Merge near-duplicates into one idea, cut what the body covers better, and cross-link when a later day refines an earlier one.

3. After each summary, update **tools_and_commands.md**. Consolidate rather than repeating daily notes.

4. Update **framework.md** when a day covers a tool or service, **design_pattern.md** when it shows a reusable pattern, **sdlc.md** when it covers an AI SDLC framework, and **doc_pattern/** when it teaches how to write or review a steering document. **metrics.md is ask-first.** When a day introduces a metric, changes how one is computed or recorded, or produces results that show a metric's strength or blind spot, don't write it. List what you found in chat under a `## Metrics` heading: the metric, new or an edit to an existing card, and a one-line note on what it adds. Ask "This lecture contained metrics. Here are some I found. Do you want to include any of these in metrics.md?" and write only the ones approved.

5. Update **project.md** when a day changes the product's architecture, decisions or gaps. Replace what is out of date. Update **business_solution.md** when a day adds a business need, or builds or measures an implementation that meets one.

6. **week_summary.md format.** Update it with each day. If a reader has to study it, it has failed; they should scan it and know where to go for depth.

   | § | Section | Form |
   |---|---|---|
   | 1 | **Status** | `In progress` or `Complete`, plus one line on what the file is for |
   | 2 | **Week Theme** | 2–3 sentences, including ideas that recur across days |
   | 3 | **The Week in One Page** | 5-row table of the load-bearing ideas and their consequences. Write last |
   | 4 | **Recall Cards** | One per day, below |
   | 5 | **Traps That Bite** | ~10–15 silent failures, below |
   | 6 | **Gaps to Revisit** | Answered table, then open gaps grouped by action, below |

   - **Recall card** (~12–18 lines): a link to the day summary, 1–2 framing sentences, a 5–8 row `| Concept | The one thing |` table, and 4–6 "Remember" bullets. No quotes, lab walkthroughs or code blocks.
   - **Traps**: `| Trap | What makes it silent | Day |`. A trap qualifies only if the operation **succeeds and the result is wrong**, such as an agent that ships code that passes but misses the intent, or a hook that never fires. Anything that fails loudly stays in the day summary.
   - **Gaps**: resolved items go in a `| Question | Resolution |` table. Open items group by action: 🔴 blocking for the project · 🟡 deferred by the instructor · 🔵 curiosity · 🟣 tool surface never shown. Merge related questions into one line.

7. **Do not** create `code_example/DayX.md` unless asked. On code-heavy days, offer one. If asked, confirm the source paths first. **`code_example/agentic_coding_X.md` is ask-first too.** When `lecture_code/plan_X/` exists, ask "Do you want me to create agentic_coding_X.md from plan_X?" and create it only if the user says yes. If a later day changes how a document is written, offer to update the existing guide in place rather than repeating it.

8. **Help the user learn.** While they work through a lab, explain and give hints. Don't write the lab's solution unless asked.

9. **Treat `lecture_code/` as source material.** Don't edit it unless asked. `plan_X/` folders hold the user's own documents (see File Purposes): read them in full when processing Day X. Read only what the current day covers or what the user names. Don't read ahead, since later material spoils the labs. If a day seems to need something else, ask.

10. **Keep the course and current facts separate.** This field moves fast. Summaries record what the course teaches. If a model, tool, statistic or claim looks outdated or wrong, flag it instead of silently correcting it.

11. **Never read, print or commit secrets.** Keep API keys in `.env` and make sure it's git-ignored.

12. **`engineering_decision.md` and `business_decision.md` are gated.** Never create or change them, in any way, without explicit approval. This overrides every other rule.
    1. While processing a day, note anything that might qualify.
    2. Propose it in chat under a `## Judgment files` heading, giving for each item: the file, new entry or edit, the habit in one line, the quote, which test it passes, its attribution, and the proposed text.
    3. End with "Approve any of these?" and stop. Write only what was approved, then fold it into `lessons.md`. Silence isn't approval, and approval doesn't carry over to later items.
    4. If nothing qualified, say "Nothing cleared the bar for the judgment files today."

    **Qualifies:** a stated principle or rule of thumb; a choice between alternatives with reasoning; an explanation of why the industry or a platform works as it does that would change how you act; a warning about a trap, silent failure, cost blow-up or misleading vendor claim; lessons from real team or operating experience.

    **Doesn't qualify:** logistics or encouragement; what a tool does; a choice with no reasoning; day-summary content rephrased as a principle; your own inference presented as the instructor's advice.

    Most days add nothing, which is the expected outcome. Don't backfill from earlier days. When in doubt, don't propose it. Before saying a topic is missing from the course, search the transcripts.

    Entry shape:
    ```markdown
    ### <Short name for the habit>
    **Source:** W1 D3 — <lab or lecture>
    **Attribution:** Stated | Demonstrated | Inferred
    **The habit:** one imperative line
    **The reasoning:** why the instructor says it works
    **Limits:** when it stops applying
    **Quote:** *"…"*
    ```

13. **Emoji are table markers, not decoration.** Use one only if it helps someone scanning find something faster.
    - Allowed in tables: 🚨 ⚠️ for severity, 🔴 🟡 🔵 🟣 for gaps, ✅ ❌ for status, 💰 for cost, ⭐ for the rare load-bearing item (2–4 per day summary).
    - Never in prose or headings. At most one per table row, and three per recall card.

14. Prefer concise, scannable formatting. Ask rather than guess the user's intent, or which week and day content belongs to.
