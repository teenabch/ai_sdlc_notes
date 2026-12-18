# Status Pattern

## Purpose
Answers **where does the work stand, how do I run it, and what's next**. The agent keeps it current after every piece of work, and the human reads it. In Maintain it also collects ideas that feed the next intent.
- **Stage:** Every stage, kept current by the agent. It is the deliverable for Maintain (Anthropic AI-Native SDLC), where you are back in the product-owner hat. See [sdlc.md](../sdlc.md).
- **File:** `docs/STATUS.md`, linked from AGENTS.md, which tells the agent to update it (W1 D2). Ideas are committed as `Maintain: ideas for later`.
- **Feeds:** the next [intent](intent_pattern.md). See [README](README.md) for the full chain.

## Must contain
From W1 D3. The course's starting file says only that the project hasn't started. By the end of the day it holds:

| Section | Holds |
|---|---|
| Where it stands | One paragraph on the current state and who it's with, plus what hasn't been tried |
| Done | One line per finished deliverable, linking to the document it produced |
| Next | What's waiting, and on whom |
| How to run | The documented start command and data commands, written for a non-technical user (required by the intent) |
| Review findings | Issues from the review, recorded before they're fixed |
| **Ideas for later** | One line per thing noticed while using the app; input to future plans |
| Coding Standards (W1 D4, your build) | A pointer to STANDARDS.md and how it's enforced |
| Hooks (W1 D4, your build) | Every hook that runs on its own: when, what it does, where it lives. "Update this list when one is added, changed or removed" |

From W1 D4, STATUS.md is one of the **living** files: it covers every change, linking into each change's folder. IMPROVE.md records each of its runs here.

## Good example
Your own: [Week1/lecture_code/plan_3/STATUS.md](../Week1/lecture_code/plan_3/STATUS.md). It has Done lines for each stage, a "How to run" section for someone non-technical, and a note that Mac and Windows are untested.

## Review checklist
- [ ] The agent updated it at each stage. Check it in each diff before committing.
- [ ] "How to run" works for someone new to the app.
- [ ] Anything untested is written down (e.g. untested platforms).
- [ ] Ideas for later come from using the app as its real user would.

## Anti-patterns

| Anti-pattern | Cost later | Source |
|---|---|---|
| Links left pointing at moved files | After the docs reorganization, every intent and plan link had to move to `docs/changes/mvp/` | W1 D4 |

## Prompt to generate it
The agent maintains it because AGENTS.md says so. To add ideas in Maintain:
```text
Here's what I noticed using the app: [your notes]. Add these to docs/STATUS.md under Ideas for later, one line each.
```

## Source
W1 D2: AGENTS.md points to STATUS and asks the agent to update it. W1 D3: used at every stage; Ideas for later in Maintain. W1 D4: living across changes; IMPROVE.md records its runs here.

## From my own use
*Notes from keeping STATUS for Accountable. Not course content.*

- W1 D4 build: [plan_4/STATUS.md](../Week1/lecture_code/plan_4/STATUS.md), compared with [plan_3/STATUS.md](../Week1/lecture_code/plan_3/STATUS.md):
  - Nine Done lines added (second-review nits, docs reorganized, standards, `npm run check`, hooks, CI, dark mode, light-mode contrast shortfalls, harness improved). Each states its test counts.
  - The **Hooks** table makes automatic behavior visible: anyone can see what runs on its own and where to change it.
  - The dark-mode line records **how** light mode was proven unchanged, not only that it was.
  - Pre-existing problems found during the change (three light-mode contrast shortfalls) are written down for the owner to decide, not silently fixed.
  - Next holds owner checks that tests can't make (dark screenshots, native date pickers).
  - Ideas for later is still empty: Maintain hasn't been done for dark mode.
