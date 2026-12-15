# AI SDLC Frameworks Compared

How the major vendors frame the software development lifecycle for the coding-agent era. Each framework is recorded as its publisher presents it, with the instructor's critique kept separate. Each publisher also sells products its lifecycle depends on, so read every card with that in mind.

## At a glance

| Publisher | Name | Stages | Artifact per stage | Vendor tilt | First seen |
|---|---|---|---|---|---|
| **Anthropic** | AI-Native Software Development Lifecycle (playbook / handbook) | Plan → Design → Build → Test → Deploy → Maintain (loops back to Plan) | Intent doc → requirements and design docs → plan doc, tests, code → evals → deploy controls (hooks) → production monitoring | Each stage maps to an activity in Claude | W1 D1 |
| **AWS** | AI-Driven Development Lifecycle (AI-DLC) v2 | *Covered later* | *Covered later* | AWS services | W1 D1 (named) |
| **Atlassian** | AI SDLC transformation playbook | *Covered later* | *Covered later* | Heavy use of Jira and Atlassian products | W1 D1 (named) |
| **Google** | Published position | *Covered later* | *Covered later* | — | W1 D1 (named) |
| **OpenAI** | Published position | *Covered later* | *Covered later* | — | W1 D1 (named) |

The course uses Anthropic's framework as its main reference (a full day in W1 D3). AWS and Atlassian come back in Week 2. Google's and OpenAI's are older and, per the instructor, less used.

---

## Anthropic — AI-Native SDLC

**Stages**

| Stage | Activity |
|---|---|
| Plan | Write an intent document, pulling from several sources |
| Design | Requirements and design documents built in a collaborative session |
| Build | Write a plan document, then tests, then code |
| Test | Run evals, which have also run throughout the build |
| Deploy | Agents deploy within controls built on hooks |
| Maintain | Agents monitor production. Output feeds back into Plan |

**Documents and gates:** Each stage can leave a document in the repo: intent in Plan, requirements and design in Design, the plan in Build. Human review of each document is the gate. W1 D3 covers this in detail. How to write each one: [intent](doc_pattern/intent_pattern.md) · [spec](doc_pattern/spec_pattern.md) · [plan](doc_pattern/plan_pattern.md).

**Human role:** Humans remain accountable for every decision that requires judgment.

**Tooling it assumes:** Claude (each stage is tied to a Claude activity) and hooks for deploy controls. The course applies it to other coding agents too.

**Vendor pitch to discount:** Partly a pitch for Claude products. The instructor finds the write-up heavy going, boilerplate-y and partly LLM-generated in feel.

**Source:** Anthropic website (linked in the course resources). Homework before W1 D3: skim it.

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

## Where they differ
*To fill in as W1 D3 and Week 2 cover each framework.*

## Mapping to the adoption levels

| Level | Description | Where the frameworks sit |
|---|---|---|
| 1 | AI autocomplete or chat | Before any AI SDLC |
| 2 | An individual using a coding agent | Personal use of the stages (e.g. intent → spec → plan) |
| 3 | A team using coding agents with shared practices | The main target of the published frameworks |
| 4 | Agents as independent team members | Deploy and Maintain stages run by agents within hooks |
| 5 | Autonomous agent teams | Software factories (Week 2) |

## Terminology warning
**ADLC** can mean the *agentic development lifecycle* (this file's subject) or the lifecycle for *building* AI agents. Ask which one is meant.
