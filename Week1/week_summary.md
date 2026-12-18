# Week 1 — Summary

## 1. Status
**In progress.** A scan-first recall layer for Week 1. Go to the day summaries for depth.

## 2. Week Theme
Getting ready for industry today: using coding agents as an individual (level 2) and consistently across a team (level 3). Recurring ideas: state the intent clearly, gate the agent's work with human-reviewed documents committed to the repo, keep the agent's context lean (progressive disclosure), share agent setup and memory through the repo, enforce standards in the harness rather than by asking, and a human stays accountable. You don't have to read every line; you ask tough questions, check evidence, and fix the harness when the agent goes wrong.

## 3. The Week in One Page
*Written when the week is complete.*

## 4. Recall Cards

### W1 D1 — Welcome and the AI SDLC teaser
[Day1_summary.md](Day1_summary.md)

Coding agents move the bottleneck from writing code to reviewing and testing it, so the SDLC has to change. Even a chat-window version of intent → spec → plan → build gives a better result than a one-shot prompt.

| Concept | The one thing |
|---|---|
| Intent | A clear one-paragraph "what and why" is the human's first job |
| Staged prompting ⭐ | Spec, then plan with success criteria, then build: better output with no edits |
| AI SDLC | Same stage names as a classic SDLC; new work and documents inside each stage |
| Anthropic AI-Native SDLC | Plan → Design → Build → Test → Deploy → Maintain, looping back |
| Adoption levels | 1 autocomplete … 5 autonomous teams; higher isn't better |
| Hiring today | Levels 2–3 (~70/30); seniors weighted to level 3 |
| Human role | Intent, judgment, taste, accountability |

**Remember**
- A working prototype isn't production software.
- "ADLC" means two things. Ask which one.
- Vendor SDLCs also pitch the vendor's products.
- Most market numbers today were unsourced; hold them loosely.
- Homework: skim Anthropic's AI-Native SDLC playbook before W1 D3.

### W1 D2 — Coding agents crash course
[Day2_summary.md](Day2_summary.md)

An agent is an LLM with tools in a loop to achieve a goal: an LLM in a harness. Configuring that harness through files at four scopes, while keeping the context window lean, is most of the day-to-day skill.

| Concept | The one thing |
|---|---|
| LLM → product | Six tricks above the model: autoregression, chat, reasoning, memory illusion, context, tools |
| Tool calling | The LLM emits text; the software does the action |
| Coding agent | Harness + model; two choices, not one |
| Progressive disclosure ⭐ | AGENTS.md and skill frontmatter point; the agent reads the rest on demand |
| Scopes ⭐ | Managed > local > project > user; single values override, lists merge |
| Permissions | Auto mode + deny/ask/allow rules; deny always wins |
| MCP / skills / plugins | Others' tools / on-demand markdown / an installable bundle |
| Context hygiene | `/compact` at ~⅓ full; `/clear` between tasks |

**Remember**
- A repo CLAUDE.md hides AGENTS.md in Claude Code.
- Team setup goes at project scope; personal choices at local or user.
- Auto mode beats Manual because of decision fatigue.
- Test models on your own task; leaderboards are blended.
- 18 frustrations: awareness is the first mitigation.

### W1 D3 — Anthropic's AI-Native SDLC, built end to end
[Day3_summary.md](Day3_summary.md)

Six familiar stages with new work inside them. The engineer wears a different hat at each stage and commits one deliverable per stage on a branch. The bottleneck moves from building to intent, review and test.

| Concept | The one thing |
|---|---|
| Hats | Product owner → engineer → QA → reviewer and release manager → product owner |
| Plan | The agent interviews you on `intent.md`; override defaults; success criteria included |
| Design | Spec with concerns at the top; three mockups, choose or combine |
| Build ⭐ | `plan.md` (files, order, risks, proof), questioned hard, then built after `/clear` |
| Test | One `npm test`, Playwright compare with the mockup, then you check the intent |
| Deploy ⭐ | Human-written `REVIEW.md`, review until clear; the agent can't pass the production gate |
| Maintain | Monitoring → diagnosis → human decides; Ideas for later in STATUS.md |

**Remember**
- Reverse traceability (spec ID → phase → test) caught what the forward map hid.
- Review depth follows size, risk and impact; always read the concerns.
- Relentless agents need measurable goals and watching for rabbit holes.
- Opus-class for plan and design, Sonnet-class for the build.
- Code quality was skipped on purpose; W1 D4 adds the harness.

### W1 D4 — Harness engineering, then dark mode through the six stages
[Day4_summary.md](Day4_summary.md)

Harness engineering changes everything around the LLM so the agent can take on bigger tasks reliably. Six practices turned the repo into a harness, then a feature went through the six stages inside it.

| Concept | The one thing |
|---|---|
| Harness engineering | Seven activities for any agent; six practices for a coding agent in a repo |
| Repo as memory ⭐ | One living `spec.md`; intent and plan per change in `docs/changes/<branch>/` |
| Enforced standards | Taste in a human-written STANDARDS.md; rules in one `npm run check` |
| Four enforcement points ⭐ | By hand · agent Stop hook (blocks once) · pre-commit (skippable) · CI (the net) |
| Security | gitleaks everywhere; prove it with a fake key on a throwaway branch |
| Harness discipline | IMPROVE.md at Deploy: fix the harness, then improve the recipe itself |
| Parallel agents | Only for independent work; one agent for a feature |

**Remember**
- Tell the agent to fix findings without weakening any rule, and to ask first.
- Only CI can't be skipped, and it only reports; check it's green before merging.
- A mistake seen twice becomes a rule or, better, a check.
- Design for a change: update the living spec; its diff is the design.
- Recursive self-improvement is hyped; nobody has made it work properly yet.

## 5. Traps That Bite

| Trap | What makes it silent | Day |
|---|---|---|
| One-shot build drops requirements | The app works and looks finished; the missing pieces (stage on new deals, mobile layout) only show if you check against the intent | W1 D1 |
| Demo mistaken for production | A prototype runs fine, which hides missing tests, security and maintainability | W1 D1 |
| CLAUDE.md present, AGENTS.md ignored | Claude Code loads one file and runs normally; your cross-agent instructions just don't apply | W1 D2 |
| MCP server declined at first prompt | Enter selects "Continue without"; the agent works, minus the tools you expected | W1 D2 |
| Config edit not saved | The file looks right in the editor; the agent reads the old one on disk | W1 D2 |
| Over-broad personal rule | "Avoid purple" quietly overrode a purple brand colour | W1 D2 |
| `@` imports bloat context | Docs look neatly split, but all of it loads into every session | W1 D2 |
| Rubber-stamping in Manual mode | Every action was "approved", so the risky one looks sanctioned | W1 D2 |
| Agent jumps to a conclusion | A confident "known problem" diagnosis leads to a full rewrite that fixes nothing | W1 D2 |
| Tests edited to pass | The suite goes green because the agent hard-coded results | W1 D2 |
| Model names or APIs downgraded | The agent swaps a newer model or API for one it knows; code still runs | W1 D2 |
| Context rot / lossy compaction | Answers degrade or forget earlier decisions with no error | W1 D2 |
| Prompt injection via MCP or web | Hidden instructions are followed as if they were yours | W1 D2 |
| Interview answered with every default | The intent looks agreed, but it records the agent's assumptions, not your decisions | W1 D3 |
| Success criteria only check features | Every feature passes and the business problem can still be unsolved | W1 D3 |
| Plan's forward requirement map looks complete | Phases can be out of order and requirements untested; only the reverse table shows it | W1 D3 |
| Green test suite taken as done | The look, the newcomer test and the problem statement need a human check | W1 D3 |
| Agent's own traceability script trusted | It reported coverage while missing gaps | W1 D3 |
| Agent chases an environmental glitch | Wi-Fi trouble read as an app bug; an hour of confident, wasted work | W1 D3 |
| Review fixes not re-reviewed | Fixes can bring new problems; a single round looks finished | W1 D3 |
| Agent passes a check by weakening it | The check goes green because a rule was disabled or loosened; nothing fails | W1 D4 |
| Stop hook gives up after one block | The agent ends its turn with checks still failing, as designed; its message may sound finished | W1 D4 |
| `--no-verify` commit | The commit succeeds with no checks run; only CI notices later | W1 D4 |
| Local merge over a red CI run | `git merge` works whatever the Actions tab says | W1 D4 |
| Fake secret with too little entropy | gitleaks passes it, so the control looks tested but wasn't | W1 D4 |
| Spec falls behind the code | Everything still passes; the living spec quietly stops describing the product | W1 D4 |
| Plan contradicts the build prompt | The plan schedules commits the human was meant to make; the build follows one of them silently | W1 D4 |
| Pixel comparison at the default threshold | Playwright's 0.2 tolerance let a one-shade change through as "no difference" (your build) | W1 D4 |

## 6. Gaps to Revisit

**Answered**

| Question | Resolution |
|---|---|
| What is the Accountable repo? | `github.com/ed-donner/accountable`, cloned to `~/projects`; checkpoints are branches (W1 D2) |
| How does Claude Code save context with MCP? | MCP tool search: names load first, definitions on demand; no Code Mode (course guide, W1 D2) |
| What are the Anthropic SDLC's documents and gates? | intent → spec + mockup → plan + code → tests → REVIEW.md + human merge → STATUS.md; one commit per stage (W1 D3) |
| What does `docs/TECH_STACK.md` commit Accountable to? | React/Vite/TS frontend, FastAPI on uv, SQLite via SQLAlchemy Core, `npm` root commands, Vitest/pytest/Playwright; Supabase and Render later (W1 D3) |
| How is the generated code's quality controlled? | Harness: STANDARDS.md, `npm run check` (format, lint, complexity, types, secrets, coverage), hooks and CI (W1 D4) |
| What are hooks, and how are they used as controls? | Agent hooks (`Stop`, `PreToolUse`) and git hooks (pre-commit); CI behind both (W1 D4) |
| How do documents scale past one change? | Living spec + `docs/changes/<branch>/` per change (W1 D4) |

**Open**

- 🔴 Pick a business domain for Accountable.
- 🔴 Check your MVP yourself: the success criteria, a newcomer test, Ideas for later in STATUS.md. (Windows first run: fine. Mac untried.)
- 🔴 Dark mode: owner check of the dark screenshots and native pickers; decide on the three light-mode contrast shortfalls; do Maintain (Ideas for later).
- 🟡 Subagents, agent teams and dynamic workflows in depth (W1 D5). Avoiding "drowning in code reviews" and mitigating the 18 frustrations (promised across the course). Security beyond gitleaks: sandboxes, MCP and API gateways, prompt injection (Week 2).
- 🟡 Real deployment (Render, Supabase), Maintain-stage monitoring and runbooks, and the team-scale version of the SDLC (later).
- 🟡 AWS AI-DLC v2 and Atlassian playbook details (Week 2).
- 🔵 Sources behind the Day 1 statistics (PRs +76%, 5× review time, 25% slop).
- 🔵 Is skipping plan mode right for your agent? The handbook suggests it; the instructor doesn't use it.
- 🔵 Course claims to check: Astral "now owned by OpenAI"; ty's release status; gitleaks' entropy threshold (~3.5).
- 🟣 Auto Mode's Soft allow / Soft deny / Hard deny hints in `/permissions`; building a company plugin marketplace; desktop and web agent surfaces; Claude Design (named, not shown); evals, observability and traces (named among the seven harness activities, not built); branch protection so a red CI blocks a merge.
