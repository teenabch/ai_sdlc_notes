# Plan Pattern

## Purpose
Answers **how** it will be built and **when it's done**. It turns the approved spec into steps and success criteria the build can follow.
- **Stage:** Build (Anthropic AI-Native SDLC). The plan document comes first, then tests, then code. See [sdlc.md](../sdlc.md).
- **Previous:** [Spec](spec_pattern.md). **Next:** build. See [README](README.md) for the full chain.

## Must contain
From W1 D1:
- **Success criteria**: explicitly requested in the prompt.
- **Steps**: the plan the agent produced had build steps.
- **Some design**: it also included design decisions.

The course's full list is still to come (W1 D3).

## Good example
*None captured yet.* One detail called out from the W1 D1 plan: "adding a deal is going to create a deal in a particular stage". It was missing from the one-shot build, which shows a plan can expose gaps left by earlier documents.

## Review checklist
From W1 D1:
- [ ] Read it through and make sure you're happy with it.
- [ ] Give the agent corrections before approving.

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| A plan without success criteria | The agent has no finish line beyond "it runs" | W1 D1 (criteria explicitly requested) |
| Letting the agent build before you approve | You skip the last checkpoint before code | W1 D1 |

## Prompt to generate it
```text
OK, that's approved. Don't start the build yet. First, please write a detailed plan with success criteria.
```
After review:
```text
OK, please start the build.
```

## Source
W1 D1: ad hoc SDLC demo.

## From my own use
*Notes from writing and reviewing plans for Accountable. Not course content.*
