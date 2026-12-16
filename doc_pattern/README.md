# Document Patterns

How to write the documents that steer a coding agent: what each must contain, how to review it, and the prompts that produce it. One file per document type. This README holds what applies across the chain.

## Index

| File | Document | Answers | SDLC stage (Anthropic) | First seen |
|---|---|---|---|---|
| [intent_pattern.md](intent_pattern.md) | Intent | **Why** build this, and roughly what? | Plan | W1 D1 |
| [spec_pattern.md](spec_pattern.md) | Spec | **What** exactly will be built? | Design | W1 D1 |
| [plan_pattern.md](plan_pattern.md) | Plan | **How** will it be built, and when is it done? | Build (first step) | W1 D1 |
| [agents_md_pattern.md](agents_md_pattern.md) | AGENTS.md / CLAUDE.md | What does the agent **always** need, and where is the rest? | Standing context (all stages) | W1 D2 |
| [skill_pattern.md](skill_pattern.md) | Skill (SKILL.md) | **When** should the agent load this know-how? | Standing context (all stages) | W1 D2 |

Add a file when the course introduces a new document type (e.g. design docs, tests and evals) and add a row here.

The first three are **chain documents**: each is gated. AGENTS.md and skills are **standing context**: always available to every step, loaded fully or on demand, and not gated.

## The chain

```
Intent ──gate──▶ Spec ──gate──▶ Plan ──gate──▶ Build
 why              what           how + done      code
```

Each arrow is a **gate**: the agent stops, a human reviews and approves, and only then does the next step start.

## Rules that apply across the chain

| Rule | Why | Source |
|---|---|---|
| Tell the agent explicitly not to start the next step yet | Without the stop instruction, it skips ahead to building | W1 D1 |
| A human reviews and approves every document | Human ownership at each stage is what improves the outcome | W1 D1 |
| Success criteria belong in the plan, not the spec | The spec defines the product; the plan defines how you'll know it's done | W1 D1 |
| Expect a later document to expose gaps in an earlier one | In W1 D1, the plan surfaced "new deal created in a chosen stage", which the one-shot build had missed | W1 D1 |
| Staging helps even when you approve unchanged | The discipline of going step by step is part of the benefit | W1 D1 |
| In real projects the documents live in the repo | They become shared context for agents, teammates and reviews | W1 D1 (Anthropic SDLC preview) |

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
