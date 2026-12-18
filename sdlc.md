# AI SDLC Frameworks Compared

How the major vendors frame the software development lifecycle for the coding-agent era. Each framework is recorded as its publisher presents it, with the instructor's critique kept separate. Each publisher also sells products its lifecycle depends on, so read every card with that in mind.

## At a glance

| Publisher | Name | Stages | Artifact per stage | Vendor tilt | First seen |
|---|---|---|---|---|---|
| **Anthropic** | AI-Native Software Development Lifecycle (playbook / handbook) | Plan → Design → Build → Test → Deploy → Maintain (loops back to Plan) | intent.md → spec.md + mockup → plan.md + code → test evidence → review + merge → monitoring, STATUS.md | Design stage built around Claude Design; each stage maps to an activity in Claude | W1 D1, in full W1 D3, in a harness W1 D4 |
| **AWS** | AI-Driven Development Lifecycle (AI-DLC) v2 | *Covered later* | *Covered later* | AWS services | W1 D1 (named) |
| **Atlassian** | AI SDLC transformation playbook | *Covered later* | *Covered later* | Heavy use of Jira and Atlassian products | W1 D1 (named) |
| **Google** | Published position | *Covered later* | *Covered later* | — | W1 D1 (named) |
| **OpenAI** | Published position | *Covered later* | *Covered later* | — | W1 D1 (named) |

The course uses Anthropic's framework as its main reference and builds the Accountable MVP with it in W1 D3. AWS and Atlassian come back in Week 2. Google's and OpenAI's are older and, per the instructor, less used.

---

## Anthropic — AI-Native SDLC

**Stages**

| Stage | Hat | Human brings | Activity | Deliverable |
|---|---|---|---|---|
| Plan | Product owner | Intent | A collaborative chat with the AI about requirements, scope, users, constraints and success criteria, which replaces tickets, refinement meetings and handoffs | `intent.md` (the handbook's *proto-spec*) |
| Design | Product owner | Taste | Turn the intent into requirements and a design; make mockups and choose the look | `spec.md` + mockup |
| Build | Engineer | Judgment | Write a plan (files that change, order of work, risks, proof), then generate the code with the agent | `plan.md` + code |
| Test | Engineer, QA engineer | Judgment | The agent runs every test layer from one command and shows evidence; the human reviews it and tests by hand | Test results |
| Deploy | Reviewer, release manager | Accountability | The agent reviews against a human-written policy; the human merges, which triggers CI/CD | Review policy, the merge |
| Maintain | Product owner | Judgment | Scripts watch production metrics; the agent diagnoses, opens a PR or follows a runbook; the human decides now or later | Status tracking (`STATUS.md`), the next intent |

**Documents and gates:** Each stage leaves a document in the repo, and human sign-off on it is the gate. The suggested intent sections are problem, proposed outcome, affected users and systems, constraints, and open questions. The course adds success criteria. Plan mode is suggested for the planning steps. Deploy has the hardest gate: *"the agent may act up to the production gate but cannot pass it."* How to write each document: [intent](doc_pattern/intent_pattern.md) · [spec](doc_pattern/spec_pattern.md) · [plan](doc_pattern/plan_pattern.md) · [review policy](doc_pattern/review_pattern.md) · [status](doc_pattern/status_pattern.md).

**Human role:** Accountable for every decision that needs judgment. The human doesn't have to read every line. Like a non-technical manager, they stay accountable by asking tough questions and checking evidence.

**Tooling it assumes:** Claude throughout; **Claude Design** for the Design stage; plan mode for planning; hooks for deploy controls; monitoring scripts and runbooks in Maintain. The course's W1 D4 harness adds the hooks and CI that the Deploy stage hands off to.

**Vendor pitch to discount:** Partly a pitch for Claude products. The handbook uses grand vocabulary (*proto-spec*, stages as *plays*).

**Instructor's critique (kept separate):**
- The six stages are common SDLC practice in different words, so what you learn transfers to other frameworks and teams.
- He uses plain Claude Code instead of Claude Design so the course isn't tied to one vendor.
- He skips plan mode: agents now reliably change only the files they're told to, and he wants documents in the repo, not in `.claude/`.
- He finds the write-up heavy going and partly LLM-generated in feel (W1 D1).
- The course runs it as one engineer (level 2) first. The team version comes later.

**Run inside a harness (W1 D4, course practice, not the handbook):** the second run, a dark-mode feature, kept the six stages and changed what surrounds them:

| Stage | Change |
|---|---|
| Plan | The intent goes in a per-change folder, `docs/changes/<branch>/intent.md`; the interview is capped at three questions |
| Design | The agent updates one living `spec.md` "as it will be once merged"; the spec's diff is the design |
| Build | The plan sits in the change folder; an agent `Stop` hook runs the quick checks every turn; a pre-commit hook on every commit |
| Test | `npm run check`: format, lint, complexity, types, secrets, tests with a coverage floor |
| Deploy | After the review: `IMPROVE.md`, a post-mortem that fixes the harness; then a push and a green CI run before the human merges |
| Maintain | Unchanged |

**Source:** Anthropic website (linked in the course resources). Applied end to end to the Accountable MVP in W1 D3, and to a feature inside a harness in W1 D4. The course's prompts are in [Week1/lecture_code/week1day3.md](Week1/lecture_code/week1day3.md) and [week1day4.md](Week1/lecture_code/week1day4.md).

## AWS — AI-DLC v2

**Stages / documents / human role / tooling:** Not yet covered.

**Notes:** Version 2 was published in 2026 (September, per the instructor). It replaced v1 from the previous year because "things have changed so much". This is the most-cited framework after Anthropic's.

## Atlassian — AI SDLC transformation playbook

**Stages / documents / human role / tooling:** Not yet covered.

**Vendor pitch to discount:** Built around Jira and other Atlassian products.

## Google and OpenAI

Both have published positions. They're older and seem less used. Not yet covered.

---

## Where they agree
- The stage names look like any classic SDLC. What changes is the work inside each stage, and the documents produced as agents do more of that work. (W1 D1)
- Humans stay accountable. Agent output passes a human approval. (W1 D1)
- A feedback loop: what comes out of Maintain (a production bug, an idea for improvement) starts the next Plan. (W1 D3)

## Where they differ
*To fill in as W1 D3 and Week 2 cover each framework.*

## Mapping to the adoption levels

| Level | Description | Where the frameworks sit |
|---|---|---|
| 1 | AI autocomplete or chat | Before any AI SDLC |
| 2 | An individual using a coding agent | One engineer running all six stages on a branch, as in W1 D3 |
| 3 | A team using coding agents with shared practices | The main target of the published frameworks |
| 4 | Agents as independent team members | Deploy and Maintain stages run by agents within hooks |
| 5 | Autonomous agent teams | Software factories (Week 2) |

## Terminology warning
**ADLC** can mean the *agentic development lifecycle* (this file's subject) or the lifecycle for *building* AI agents. Ask which one is meant.
