# Document Patterns

How to write the documents that steer a coding agent: what each must contain, how to review it, and the prompts that produce it. One file per document type. This README holds what applies across the chain.

## Index

| File | Document | Answers | SDLC stage (Anthropic) | First seen |
|---|---|---|---|---|
| [intent_pattern.md](intent_pattern.md) | Intent | **Why** build this, roughly what, and what counts as success? | Plan | W1 D1 |
| [spec_pattern.md](spec_pattern.md) | Spec + mockup | **What** exactly will be built, and how will it look? | Design | W1 D1 |
| [plan_pattern.md](plan_pattern.md) | Plan | **How** will it be built, and how will we prove it? | Build (first step) | W1 D1 |
| [review_pattern.md](review_pattern.md) | Review policy (REVIEW.md) | What must be true **before it merges**? | Deploy | W1 D3 |
| [status_pattern.md](status_pattern.md) | STATUS.md | **Where** does it stand, how do I run it, what's next? | All stages; Maintain | W1 D3 |
| [agents_md_pattern.md](agents_md_pattern.md) | AGENTS.md / CLAUDE.md | What does the agent **always** need, and where is the rest? | Standing context (all stages) | W1 D2 |
| [skill_pattern.md](skill_pattern.md) | Skill (SKILL.md) | **When** should the agent load this know-how? | Standing context (all stages) | W1 D2 |
| [standards_pattern.md](standards_pattern.md) | STANDARDS.md | **How** do I want code written here? | Standing context; checked in Deploy | W1 D4 |
| [improve_pattern.md](improve_pattern.md) | IMPROVE.md | What went wrong, and what in the **harness** should change? | Deploy, after the review fixes | W1 D4 |

Add a file when the course introduces a new document type (e.g. design docs, tests and evals) and add a row here.

Intent, spec, plan and the review policy are **chain documents**: each is gated by a human. STATUS.md is a **running record**: the agent keeps it current, and the human reads it. AGENTS.md, skills and STANDARDS.md are **standing context**: always available to every step, loaded fully or on demand, and not gated. IMPROVE.md is a **harness recipe**: the agent follows it at Deploy to change the standing context.

**Where they live (W1 D4).** Two kinds of file, so the repo works for many changes:

| Kind | Files | Lifetime |
|---|---|---|
| Living, central | `docs/spec.md`, `docs/STATUS.md`, `docs/STANDARDS.md`, `docs/REVIEW.md`, `docs/IMPROVE.md`, `AGENTS.md` | Updated by every change |
| Per change | `docs/changes/<branch>/intent.md`, `plan.md`, evidence | Written for one change, then history |

## The chain

```
Intent ──gate──▶ Spec + mockup ──gate──▶ Plan ──gate──▶ Build ──▶ Test ──gate──▶ Review ──▶ Improve ──gate──▶ Merge
 why              what, look              how + proof     code      evidence       REVIEW.md   IMPROVE.md  CI green,
 (per change)     (living spec)           (per change)    Stop hook npm run check             fixes harness  human only
   ▲                                                                                                             │
   └────────────── STATUS.md: Ideas for later (Maintain) ◀───────────────────────────────────────────────────────┘
```

Each gate is a human approval, recorded as a commit on the change's branch (W1 D3). The agent stops at each one, and only after approval does the next step start. The last gate, the merge, is passed only by the human, after a green CI run (W1 D4).

## Rules that apply across the chain

| Rule | Why | Source |
|---|---|---|
| Tell the agent explicitly not to start the next step yet | Without the stop instruction, it skips ahead to building | W1 D1 |
| A human reviews and approves every document | Human ownership at each stage is what improves the outcome | W1 D1 |
| Success criteria start in the intent; the spec maps them to requirements and the plan's Proof maps them to tests | An agent can check them, so stating them early lets every later document trace back to them | W1 D1, refined W1 D3 |
| Include success criteria no test can check, and do those checks by hand | Passing tests are necessary but not enough; the look and the newcomer test need a person | W1 D3 |
| The agent changes only the document it was asked for, and raises changes to the others | The spec step flagged a needed `TECH_STACK.md` change, and the plan listed its spec corrections; the human approves each | W1 D3 |
| Tell the agent which file to write; plan mode isn't needed | Agents now reliably change only the files they're told to, and the documents belong in the repo | W1 D3 (instructor's practice; the handbook suggests plan mode) |
| Match review depth to size, risk and impact | Read the concerns closely; scanning the rest is enough for an MVP | W1 D3 |
| Start the build and each review in a fresh session (`/clear`) | The document carries the context the step needs; the instructor clears so the session is "completely fresh" | W1 D3 |
| Expect a later document to expose gaps in an earlier one | In W1 D1, the plan surfaced "new deal created in a chosen stage", which the one-shot build had missed | W1 D1 |
| Staging helps even when you approve unchanged | The discipline of going step by step is part of the benefit | W1 D1 |
| The documents live in the repo, one commit per deliverable | They become shared context for agents, teammates and reviews, and the git log shows the stages | W1 D1, done in W1 D3 |
| ⭐ One living spec; intent and plan per change in `docs/changes/<branch>/` | The spec says what the product is now; a change's intent and plan become history once merged | W1 D4 |
| The agent reads the spec first and only the current change's folder | Progressive disclosure: older changes are read only to debug or to learn why | W1 D4 |
| Design updates the spec "as it will be once this change is merged" | The spec's diff is the design you review | W1 D4 |
| Documents must not contradict each other's rules | The dark-mode plan said "commit after each phase" while the build prompt said "leave the commits to me"; IMPROVE.md caught it | W1 D4 |
| When a document or the agent gets something wrong, fix the harness too | IMPROVE.md turns a mistake seen twice into a rule or a check | W1 D4 |

Reusable guides: the document set (why each file, its skeleton, how to scale it): [agentic_coding_3.md](../Week1/code_example/agentic_coding_3.md). The harness files and the per-change layout: [agentic_coding_4.md](../Week1/code_example/agentic_coding_4.md).

## Card format for each pattern file

Every document file uses the same sections:

| Section | What it holds |
|---|---|
| **Purpose** | The question it answers and the SDLC stage that produces it |
| **Must contain** | Required content, as the course teaches it |
| **Good example** | A short real example from the course or from Accountable |
| **Review checklist** | What to check before approving |
| **Anti-patterns** | What makes it weak, and what that costs later |
| **Prompt to generate it** | The prompt or gate instruction that gets the agent to write it |
| **Source** | Days that taught or refined it |
| **From my own use** | Clearly labelled notes from writing these for Accountable; not course content |

## Ground rules for this folder
- Record what the course teaches, cited by day. Rewrite a rule in place when a later day refines it.
- Keep personal experience in the **From my own use** section, separate from course content.
- Vendor-specific formats (Anthropic, AWS, Atlassian) go in the card with the vendor named. The cross-vendor comparison lives in [sdlc.md](../sdlc.md).
