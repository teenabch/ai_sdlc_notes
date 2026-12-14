# W1 D1 — Welcome, the AI-Native Engineer, and a First Look at the AI SDLC

**Day type:** Theory (green day). It mixes course orientation, a market overview and two hands-on claude.ai demos.

> §1.2 uses **Claims to hold at arm's length** in place of Rules & Reflexes. Most of today's numbers are unsourced industry statistics, and the SDLC framing comes from vendors.

---

## 1. Key Takeaways

### 1.1 Core Model

1. **Intent is the human's first job.** The day opens with a one-paragraph intent ("build me a simple sales pipeline tracker…") pasted into claude.ai. Thirty seconds later there's a working Kanban prototype. The lesson: when you state clearly *what* you want, an LLM can build a convincing prototype. Whether coding agents can build *production-grade, enterprise* software is the question the rest of the course answers ("yes").

2. **Staging beats one-shot, even with no edits.** The same intent, wrapped as *"This is my intent… Do not start development yet. First write a detailed spec and get my OK"*, then a plan with success criteria, then the build, gave a clearly better app. The Add Deal form included a stage, there were Won/Lost actions and a reset menu, and the mobile layout no longer needed horizontal scrolling. The instructor changed none of the documents. The discipline of going stage by stage, with human ownership of each document, improved the result. This is a small-scale preview of the AI SDLC.

3. **The SDLC has to change because the bottleneck moved.** In the traditional SDLC (Agile, Waterfall), development was the longest, hardest phase. With coding agents, development gets easier, while review and testing get harder (PR counts are up, and reviews take longer). Work becomes more parallel, iterative and autonomous. That needs new vocabulary and a new process: the **AI SDLC**, also called the agentic SDLC or ADLC.

4. **Five levels of adoption, and higher isn't better.** (1) AI autocomplete or chat, (2) an individual using a coding agent, (3) a team using coding agents with shared practices and an SDLC, (4) agents as independent team members (e.g. given a Jira ticket, they raise a PR, and a human approves), (5) autonomous agent teams. Most projects belong at levels 2–4. Hiring demand today sits at levels 2–3 (about 70/30), and senior roles weight level 3 more heavily. Week 1 covers levels 2–3. Week 2 covers levels 3–4.

5. **What humans keep, beyond code review:** **intent** (the idea and the business problem), **judgment** (direction, architecture, verifying outcomes, success criteria), **taste** (an instinct for the right thing, not only the visual style) and, above all, **accountability**. In Anthropic's words, humans remain accountable for every decision that requires judgment. The course project's name, *Accountable*, carries this second meaning.

### 1.2 Claims to hold at arm's length

| Claim | Source given | Why hold it loosely |
|---|---|---|
| PRs up 76% on average; public GitHub PRs up 3× year on year | "The data" (unnamed) | No source named; PR volume isn't value delivered |
| PRs take 5× as long to review | Unnamed | No baseline or population given |
| 25% of open-source PRs are low-quality "AI slop" | Unnamed | "Slop" isn't defined |
| 19% of job postings include reviewing AI outputs | Instructor's job-posting analysis | Depends on how postings were classified |
| Junior openings fell from ~30% to ~10% of roles; pure front-end roles fell sharply | Unnamed | Trend is plausible, but the figures have no source |
| Large-company adoption: ~25% autocomplete only, ~60% solo coding agents, ~10% team practice, ~3% agents as teammates, tiny share autonomous | "My estimate based on industry reports" | Explicitly an estimate |
| ~9,000 of 50,000 postings require AI-assisted coding; 34% name a tool (Copilot > Claude Code > Cursor > Codex); 9% name MCP, skills or subagents; 5% name a lifecycle method | Instructor's own analysis | Single analyst; classification by level is a judgment call |
| Anthropic, AWS and Atlassian each publish "the" AI SDLC | Vendor playbooks | Each one also sells its products (Claude, Jira); the instructor flags this for Atlassian and Anthropic |
| Anthropic's playbook | Anthropic website | The instructor calls it "heavy going", "boilerplate-y" and partly LLM-generated in feel |
| Coding agents can build production-grade enterprise software | Instructor | Asserted on Day 1; the course is the evidence |

### 1.3 Worth knowing

- **Mixed industry signals on usage:** for a while some employers measured engineers by AI usage and tokens consumed (a developer in India was reportedly warned for low Cursor requests). Costs climbed, and companies flipped to capping coding-agent spend per engineer per month.
- **The JPMorgan ladder** shows how expectations rise with seniority. Software engineer: critically evaluate and refine AI output (level ~2). Lead: drive team adoption of approved AI practices (level 2–3). Senior lead: adoption and governance *across teams* (level 3). Principal: reuse-first, AI-enabled patterns and governance across the SDLC and toolchain (level 3, possibly 4).
- **"ADLC" is ambiguous.** It can mean the *agentic development lifecycle*, which uses agents to build software (this course), or the lifecycle for *building* AI agents (the instructor's FDE course). Ask which one is meant.
- **Course relationships:** this course is about *using* coding agents to build any software. The AI FDE course is about *building* AI agents. The *AI Coder* course (course 2 of the AI engineering program) covers Claude Code, Codex and Copilot basics, and is the stepping stone if W1 D2 is too intense.

---

## 2. Terminology

| Term | Meaning |
|---|---|
| **SDLC** | Software Development Lifecycle: the process a team follows from inception to delivery and maintenance. Classic examples: Agile, Waterfall |
| **AI SDLC** | A new SDLC for the coding-agent era. Same idea, rebuilt around agents. Also called *agentic SDLC* or *ADLC* |
| **AI-Native SDLC** | Anthropic's name for its version |
| **AI-DLC** | AWS's *AI-Driven Development Lifecycle* (v2, 2026) |
| **Intent** | A concise statement of what you want built and why: the business problem |
| **Spec** | A detailed description of what will be built, reviewed before any code |
| **Plan** | How it will be built, with steps and success criteria, reviewed before the build |
| **Coding agent** | A tool that writes and edits code autonomously: Claude Code, Cursor, Copilot, Codex |
| **Harness / scaffolding** | What you put around a coding agent to get reliable results (W1 D4) |
| **Taste** | A gut instinct for the right thing to do in a situation, not only aesthetics |
| **AI slop** | Low-quality AI-generated output, e.g. PRs |
| **Token maxing** | Inflating AI usage when usage is being measured |
| **Software factory** | Frontier topic for Week 2 |

---

## 3. Frameworks & Services

| Tool | Role today |
|---|---|
| **claude.ai** (free plan) | Used for both demos. Builds an **artifact** (a runnable app) from a prompt. The model used was Sonnet 5.5, but any model works |
| **Claude artifacts** | Shareable via the dropdown → copy link. On the free plan the link isn't public, so log in with the same account on your phone to view it |
| Claude Code, Cursor, GitHub Copilot, Codex | Named only; covered from W1 D2 |

See [framework.md](../framework.md).

---

## 4. Workflows

### 4.1 One-shot prototype (demo 1)
Paste the intent and let it build. Result: five-stage pipeline, five example deals, column totals, moving deals between stages, an Add Deal form. Weaknesses: the new-deal form had no stage, and the mobile view needed horizontal scrolling.

### 4.2 Ad hoc SDLC (demo 2)
1. Paste the same intent, prefixed with **"This is my intent"**.
2. Append **"Do not start development yet. First, please write a detailed spec and get my OK."**
3. Review the spec and correct it (the instructor approved it unchanged).
4. **"OK, that's approved. Don't start the build yet. First, please write a detailed plan with success criteria."**
5. Review the plan and correct it.
6. **"OK, please start the build."**

Result: a noticeably better app on the first attempt, not cherry-picked.

### 4.3 Anthropic AI-Native SDLC, preview
Six stages, each tied to an activity in Claude and each able to leave a document in the repo:

| Stage | What happens |
|---|---|
| **Plan** | Write an intent document, pulling from several sources |
| **Design** | Requirements and design documents from a collaborative session |
| **Build** | Plan document → tests → code |
| **Test** | Evals run, as they also did throughout the build |
| **Deploy** | Agents deploy within controls built on **hooks** |
| **Maintain** | Agents monitor production. Feeds back into Plan |

The stages look like any SDLC. What's new is what happens inside each stage when working with agents, and the document produced at each step. Demo 2 already did intent → spec → plan. Full treatment in W1 D3. See [sdlc.md](../sdlc.md).

---

## 5. Gotchas

| | Gotcha | Why it matters |
|---|---|---|
| ⚠️ | A one-shot prototype looks complete but quietly drops requirements (no stage on new deals, poor mobile layout) | You only notice the gaps if you go looking; a spec and a plan surface them |
| | A toy demo isn't production software | LLM prototypes are expected; production quality needs the full lifecycle |
| | "ADLC" means two different things | Confusing it with "building agents" leads to the wrong material |
| | Free-plan artifact links aren't shareable | Log in with the same account on another device |
| | Usage-based performance metrics flipped to spend caps | Rewarding token use drove costs up, and policy reversed |

---

## 6. The Project: Accountable

The product is built across both weeks and ends as the capstone. It starts as a CRM like the pipeline tracker, then grows into a complete **business operating system**. Each student builds their own version for their own business area, publishable as their own deliverable. See [project.md](../project.md).

---

## 7. Resources

- Course resources: linked from the first lecture → instructor's homepage → Week 1 Day 1 (the pipeline-tracker prompt).
- **Homework before W1 D3:** skim Anthropic's AI-Native SDLC playbook (linked in the course resources).
- Bonus lecture at the end of the course: links and discounts for the instructor's other courses, and a suggested order.

---

## 8. Next

**W1 D2:** the first practical (yellow) day, a crash course in coding agents.
