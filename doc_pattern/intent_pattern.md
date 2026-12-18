# Intent Pattern

## Purpose
Answers **why** build this and roughly **what**, at business level, as a business person rather than a technologist would put it. Writing it is the human's first responsibility in the AI SDLC. The Anthropic handbook calls it a *proto-spec*.
- **Stage:** Plan (Anthropic AI-Native SDLC). You wear the product-owner hat and bring the intent. See [sdlc.md](../sdlc.md).
- **File:** `docs/changes/<branch>/intent.md`, one per change (W1 D4; `docs/intent.md` in W1 D3), committed as `Plan: intent.md agreed`. Once merged it's history; the living `spec.md` carries the problem statement forward.
- **Next in the chain:** [Spec](spec_pattern.md). See [README](README.md) for the full chain.

## Must contain
**As a repo document (W1 D3).** The handbook's sections, plus success criteria, which the instructor always adds:

| Section | Holds | Accountable example |
|---|---|---|
| Problem | What's wrong today, in business terms | Customers and sales live in spreadsheets, inboxes and people's heads; nobody can see what happened last |
| Proposed outcome | What the product is and does, at the level of screens and records | A one-person sales CRM: dashboard, organizations, contacts, deals, pipeline; four record types; sample data; the look |
| Affected users and systems | Who uses it, who signs it off, what it connects to | One salesperson daily; the project owner checks it by hand; no other systems |
| Constraints | Technology, running conditions, scale, and what's **not in the MVP** | One command on Mac, Linux and Windows; ~1,000 contacts and 500 deals; no sign-in, dark mode or AI features |
| Success criteria | Numbered, checkable statements of "built properly", including by-hand checks | 9 criteria, from a one-command start to "the owner uses it and has the final say" |
| Open questions | What's deliberately deferred to a later intent | Several users and sign-in; access beyond one computer |

Success criteria matter because an agent can check them. Include at least one that goes back to the **problem statement**, not only to the features (the interview caught this gap in W1 D3).

**For a feature (W1 D4).** Shorter: Problem, Proposed outcome, Constraints, **Not in this change**, Success criteria. After the interview the agent adds **Decisions made with the owner**. Constraints can protect what exists ("Light mode looks exactly as it does today, apart from the toggle") and the design ("Colors stay in one place, as tokens"). Success criteria can name evidence: a check passing, a new end-to-end test, screenshots saved in the change folder.

**As a chat prompt (W1 D1).** One paragraph: what to build with a familiar reference point, who uses it and why, the delivery constraint, the core data, the core behavior, and the starting data.

## Good example
Repo version: the course's `docs/intent.md` for the Accountable MVP, sharpened by the interview. Your own version is in [Week1/lecture_code/plan_3/intent.md](../Week1/lecture_code/plan_3/intent.md).

Chat version (W1 D1, paraphrased):
> Build me a simple sales pipeline tracker, a tool like a prototype of salesforce.com, that lets salespeople look at different deals that they might close. Build it as an artifact I can open on my phone. Each deal has a company name, contact, dollars, and a stage. Show the deals by column. Let me move them between them and start with five example deals.

## Review checklist
From W1 D3:
- [ ] Answer every interview question as yourself. Override the recommended answer where your judgment or taste differs.
- [ ] Check that the problem statement is actually solved by the outcome, not just restated (e.g. "what happened last with a customer" needed an organization timeline).
- [ ] Every value that drives behavior is stated (e.g. the probability of close for each stage).
- [ ] Data rules for edge cases are stated: what deletes cascade, what's required, what changes automatically.
- [ ] A success criterion ties back to the problem statement.
- [ ] Read the diff in Source Control and check every changed file (the agent also updates STATUS.md).
- [ ] It reflects *your* intent. You own it, even though the agent helped write it.

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| Sending the intent straight to build | The app works but quietly drops requirements (no stage on new deals, poor mobile layout) | W1 D1 |
| Taking every recommended answer in the interview | The intent records the agent's defaults rather than your decisions | W1 D3 |
| Success criteria that only check features | Everything gets built and the business problem may still be unsolved | W1 D3 |
| Unstated numbers ("each stage has a probability") | The agent picks them, and they drive the dashboard and the pipeline | W1 D3 |
| Writing technology choices into the intent | The intent is business-level; the stack goes in `TECH_STACK.md` | W1 D3 |

## Prompt to generate it
Sharpen an existing intent (W1 D3):
```text
Read docs/intent.md and interview me about anything unclear or missing: scope, users, constraints and what success looks like. Then update intent.md with my answers.
```
Claude Code asks in rounds of multiple-choice questions, with its recommendation first. You can type your own answer. You can also start from an empty file and let the interview build the whole intent.

For a feature, with the intent text supplied (W1 D4):
```text
Create docs/changes/<branch>/intent.md with the text below. Then read it with docs/spec.md and ask me about anything unclear, at most three questions. Update the intent with my answers.
```

Pass an intent in chat (W1 D1):
```text
This is my intent:
<intent paragraph>
Do not start development yet. First, please write a detailed spec and get my OK.
```

## Source
W1 D1: both pipeline-tracker demos and the "four human responsibilities". W1 D3: the Plan stage, with the interview on Accountable's `docs/intent.md`. W1 D4: a feature intent (dark mode) in its change folder, capped at three questions.

## From my own use
*Notes from writing intents for Accountable. Not course content.*

- W1 D3 build: [plan_3/intent.md](../Week1/lecture_code/plan_3/intent.md). I kept a contact's organization and a deal's main contact optional, so a lead can come in before their company is known. The instructor made organization required.
- It states the rule for a blank link ("None", and it can stay blank on edit). That rule was needed once a link could be optional or cleared by a delete.
- W1 D4 dark mode: [plan_4/dark-mode/intent.md](../Week1/lecture_code/plan_4/dark-mode/intent.md). The Decisions section records exact values (`#04232E` page, black panels, Negotiation lifted to `#2A7690` in dark mode only), and one decision about proof: light mode is checked by comparing screenshots from before and after. Writing *how* a constraint will be proven into the intent made the plan's Phase 0 obvious.
